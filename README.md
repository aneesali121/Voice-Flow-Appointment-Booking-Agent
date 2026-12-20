# Voice Flow Appointment Booking Agent

An AI voice appointment booking agent for salons. Visitors book, cancel, and check appointments by speaking or typing, in five languages. Services include Haircut, Thai Massage, Facial, and Grooming.

## Repository structure

- `index.html`: the live dashboard and booking assistant (static site, deployed on Vercel)
- `vercel.json`: Vercel settings and security headers
- `backend/`: Next.js and TypeScript backend with the chat API, Supabase schema, and deployment guide

## Run the dashboard

Open `index.html` in Chrome or Edge. The microphone works only on `https://` or `localhost`.

To deploy: run `npx vercel --prod` from this folder, or import this repository into Vercel (Framework preset: Other, no build command).

## Run the backend

See `backend/DEPLOY.md` for Supabase setup, environment variables, and Vercel deployment.

## Security

- This repository contains no API keys, passwords, or real `.env` files.
- Store secrets only in Vercel's Environment Variables. Use `backend/.env.example` as the template for variable names.
- Never commit `.env` or `.env.local`.

## Status

Prototype. The dashboard uses demo data and sample replies. The backend is not yet connected to live business data or a live AI model.
