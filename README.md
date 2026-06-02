# Animated Video Generator

A web application that generates animated videos based on text descriptions using AI-powered animation synthesis.

## Features

- **Text-to-Animation**: Input descriptions and generate animated videos
- **Multiple Styles**: Support for different animation styles (Ghibli-inspired, 2D, 3D, etc.)
- **Real-time Preview**: See generated animations in real-time
- **Video Export**: Download generated videos in multiple formats
- **History**: Keep track of previously generated videos
- **Customization**: Adjust animation speed, duration, and effects

## Tech Stack

- **Frontend**: React, TypeScript, Tailwind CSS
- **Backend**: Node.js, Express
- **Video Generation**: FFmpeg, Three.js
- **API**: OpenAI/Stability AI for scene understanding
- **Database**: MongoDB for storing video metadata

## Installation

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn
- FFmpeg installed on system

### Setup

1. Clone the repository
```bash
git clone https://github.com/tejaswinibiradar14-hub/tejaswini.git
cd tejaswini
```

2. Install dependencies
```bash
# Install root dependencies
npm install

# Install frontend dependencies
cd frontend && npm install

# Install backend dependencies
cd ../backend && npm install
```

3. Create environment variables
```bash
# Create .env file in backend directory
cp backend/.env.example backend/.env
# Edit with your API keys
```

4. Start the application
```bash
# Start backend (from backend directory)
npm start

# Start frontend (from frontend directory)
npm start
```

## Usage

1. Open the web browser to `http://localhost:3000`
2. Enter your video description
3. Select animation style and parameters
4. Click "Generate"
5. Wait for video processing
6. Preview and download your video

## Project Structure

```
tejaswini/
├── frontend/          # React frontend application
├── backend/           # Express backend server
├── scripts/           # Utility scripts
└── docs/              # Documentation
```

## API Endpoints

- `POST /api/videos/generate` - Generate a video from description
- `GET /api/videos` - List generated videos
- `GET /api/videos/:id` - Get video details
- `DELETE /api/videos/:id` - Delete a video

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

MIT License - see LICENSE file for details
