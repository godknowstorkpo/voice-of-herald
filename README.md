# voice-of-herald
import express from 'express';
import http from 'http';
import path from 'path';
import { fileURLToPath } from 'url';
import cors from 'cors';
import helmet from 'helmet';
import jwt from 'jsonwebtoken';
import formidable from 'formidable';
import fs from 'fs';
import mime from 'mime';
import Database from 'better-sqlite3';
import { Server as SocketIOServer } from 'socket.io';
import { createProxyMiddleware } from 'http-proxy-middleware';
import { spawn } from 'child_process';


const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);


const app = express();
const server = http.createServer(app);
const io = new SocketIOServer(server, { cors: { origin: '*' } });


// ENV
const PORT = process.env.PORT || 8080;
const JWT_SECRET = process.env.JWT_SECRET || 'change-me';
const HOST_NAMES = (process.env.HOST_NAMES || '').split(',').map(s => s.trim()).filter(Boolean);
const ICECAST_PORT = process.env.ICECAST_PORT || 8000;
const ICECAST_MOUNT = process.env.ICECAST_MOUNT || '/live';
const PUBLIC_BASE_URL = process.env.PUBLIC_BASE_URL || `http://localhost:${PORT}`;


// Paths
const DATA_DIR = path.join(process.cwd(), 'data');
const UPLOAD_DIR = path.join(process.cwd(), 'uploads');
const REC_DIR = path.join(process.cwd(), 'recordings');
fs.mkdirSync(DATA_DIR, { recursive: true });
fs.mkdirSync(UPLOAD_DIR, { recursive: true });
fs.mkdirSync(REC_DIR, { recursive: true });


// DB
const db = new Database(path.join(DATA_DIR, 'voh.db'));
db.pragma('journal_mode = WAL');
db.exec(`
CREATE TABLE IF NOT EXISTS uploads (id TEXT PRIMARY KEY, name TEXT, url TEXT, size TEXT);
CREATE TABLE IF NOT EXISTS programs (id TEXT PRIMARY KEY, title TEXT, url TEXT, size TEXT, at TEXT);
`);


// State
let liveState = 'OFF'; // OFF | PRELIVE | LIVE
db.prepare('INSERT
