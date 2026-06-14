# Setup Guide

## Prerequisites

1. **Node.js** (v16 or higher)
2. **TikTok API Access**: https://developer.tiktok.com/
3. **Affiliate Network Accounts**

## Installation Steps

### 1. Clone Repository
```bash
git clone https://github.com/azrilhkm2000-cmd/tiktok-affiliate-bot.git
cd tiktok-affiliate-bot
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Configure Environment Variables
```bash
cp .env.example .env
```

Edit `.env` and add your credentials

### 4. Initialize Database
```bash
npm run migrate
```

### 5. Start the Bot
```bash
npm run dev
```
