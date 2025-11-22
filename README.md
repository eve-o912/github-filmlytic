# Filmlytic - TUFA Voting System

A transparent, blockchain-enabled voting system for The Upcoming Filmmakers Award (TUFA).

## Features

- QR code-based voter authentication
- Real-time vote tracking and display
- Blockchain recording on Base Sepolia
- Live results dashboard
- Admin panel for session management
- Film catalog management

## Tech Stack

- Next.js 16
- Supabase (Database & Real-time)
- Ethers.js (Blockchain integration)
- Tailwind CSS
- TypeScript

## Setup

1. Install dependencies: `npm install`
2. Configure environment variables (Supabase keys)
3. Run database migrations from `/scripts` folder
4. Start development server: `npm run dev`

## Usage

- Admin: `/profile` - Manage voting sessions and voters
- Voting: `/vote?token=<qr_token>` - Cast votes (requires QR code)
- Live Display: `/live-display` - Real-time results for big screen
- Results: `/results` - Complete rankings
