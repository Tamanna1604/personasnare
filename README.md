# PersonaSnare - Honeypot Chat System

A sophisticated honeypot system designed to detect and log social engineering attacks through a chat interface.

## Features

- **Interactive Chat Interface**: Real-time chat system that mimics customer support
- **Intelligent Response Generation**: Rule-based responses to lure attackers
- **Real-time Admin Dashboard**: Monitor attacks as they happen
- **Comprehensive Logging**: Track IP addresses, user agents, messages, and responses
- **Statistics Dashboard**: View attack metrics and trends

## Quick Start

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or cloud)

### Installation

1. **Install server dependencies:**
```bash
npm install
```

2. **Install client dependencies:**
```bash
cd client
npm install
cd ..
```

3. **Start MongoDB:**
```bash
# If using local MongoDB
mongod

# Or use MongoDB Atlas (cloud)
# Update MONGODB_URI in your environment
```

4. **Start the server:**
```bash
npm run dev
```

5. **Start the client (in a new terminal):**
```bash
npm run client
```

6. **Access the application:**
- Chat Interface: http://localhost:3000
- Admin Dashboard: http://localhost:3000 (switch to Admin tab)

## Project Structure

```
personasnare/
├── server.js              # Main server file
├── package.json           # Server dependencies
├── client/                # React frontend
│   ├── src/
│   │   ├── App.js         # Main React component
│   │   ├── index.js       # React entry point
│   │   └── index.css      # Styling
│   ├── public/
│   │   └── index.html     # HTML template
│   └── package.json       # Client dependencies
└── README.md
```

## API Endpoints

### Chat API
- `POST /api/chat` - Send a message and get response
- `GET /api/logs` - Get chat logs (admin only)
- `GET /api/stats` - Get statistics (admin only)

### WebSocket
- Real-time updates for admin dashboard
- New message notifications

## How It Works

1. **Attacker Interaction**: Users interact with the chat interface
2. **Response Generation**: System generates honeypot responses based on keywords
3. **Logging**: All interactions are logged with metadata
4. **Real-time Monitoring**: Admins can monitor attacks in real-time
5. **Analysis**: Statistics help identify attack patterns

## Honeypot Responses

The system generates contextual responses based on message content:
- Password-related queries → Request for credentials
- Account issues → Ask for account details
- Security concerns → Request personal information
- Payment problems → Ask for payment details

## Security Features

- IP address tracking
- User agent logging
- Session management
- Real-time attack monitoring
- Comprehensive audit trail

## Environment Variables

Create a `.env` file in the root directory:
```
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb://localhost:27017/personasnare
```

## Production Deployment

1. Build the client:
```bash
cd client
npm run build
cd ..
```

2. Set environment variables:
```bash
NODE_ENV=production
```

3. Start the server:
```bash
npm start
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

MIT License - see LICENSE file for details

## Disclaimer

This tool is for educational and authorized security testing purposes only. Use responsibly and in accordance with applicable laws and regulations.
"# personasnare" 
