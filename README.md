# 🔐 Encrypted Chat Application

A professional end-to-end encrypted chat application built with Next.js, Socket.IO, and AES-256 encryption.

## ✨ Features

### Core Functionality
- ✅ **Real-time Messaging** - Instant message delivery using Socket.IO
- ✅ **AES-256 Encryption** - Client-side encryption/decryption of all messages
- ✅ **Message History** - Persistent storage of encrypted messages in localStorage
- ✅ **Online Users** - Real-time tracking of active users
- ✅ **Typing Indicators** - See when other users are typing
- ✅ **Message Timestamps** - WhatsApp-style timestamps on all messages
- ✅ **Connection Status** - Visual indicators for connection state

### Security Features
- 🔒 **Client-Side Encryption** - Messages encrypted before transmission
- 🔒 **Secure Key Storage** - Encryption keys stored in browser localStorage
- 🔒 **Key Management** - Export, import, and reset encryption keys
- 🔒 **Encryption Visualization** - Toggle to view encrypted message data
- ⚠️ **Security Warnings** - Clear documentation of security risks

### UI/UX Features
- 🎨 **WhatsApp-Style Design** - Modern, professional chat interface
- 🎨 **Animated Chat Bubbles** - Smooth animations for messages
- 🎨 **Gradient Background** - Beautiful teal/emerald gradient
- 🎨 **Responsive Design** - Works on all screen sizes
- 🎨 **Error Notifications** - Toast-style notifications for errors/success
- 🎨 **Settings Panel** - Easy access to key management and history

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ installed
- npm or yarn package manager

### Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd encrypted-chat
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser to `http://localhost:3000`

5. Open multiple tabs/windows to test real-time chat

## 🏗️ Architecture

### Tech Stack
- **Frontend**: Next.js 16, React 19, TypeScript
- **Styling**: Tailwind CSS 4
- **Real-time**: Socket.IO
- **Encryption**: CryptoJS (AES-256)
- **Icons**: React Icons

### Project Structure
```
encrypted-chat/
├── app/
│   ├── page.tsx          # Main chat component
│   ├── layout.tsx        # Root layout
│   └── globals.css       # Global styles
├── utils/
│   ├── crypto.ts         # Encryption/decryption logic
│   └── storage.ts        # Message history storage
├── server.cjs            # Socket.IO server
├── SECURITY.md           # Detailed security documentation
└── package.json
```

## 🔐 Security Implementation

### Encryption Process

1. **Key Generation**
   - Random 256-bit key generated on first use
   - Stored in browser localStorage
   - Persists across sessions

2. **Message Encryption**
   ```typescript
   plaintext → AES-256 encryption → ciphertext → Socket.IO → Server
   ```

3. **Message Decryption**
   ```typescript
   Server → Socket.IO → ciphertext → AES-256 decryption → plaintext
   ```

### Security Considerations

⚠️ **IMPORTANT: This is a demonstration application. For production use, see SECURITY.md**

#### Current Limitations
1. **localStorage Vulnerability** - Keys accessible via JavaScript, vulnerable to XSS
2. **Shared Key Model** - All users share the same encryption key
3. **No Key Exchange Protocol** - No Diffie-Hellman or similar
4. **No Authentication** - No user authentication system

#### Production Recommendations
See `SECURITY.md` for comprehensive security documentation including:
- Detailed risk analysis
- Production security recommendations
- Web Crypto API implementation examples
- Key exchange protocols
- Compliance considerations

## 📱 Usage

### Joining the Chat
1. Enter your username
2. Click "Join Chat"
3. Start sending encrypted messages

### Sending Messages
- Type your message in the input field
- Press Enter or click the send button
- Messages are automatically encrypted before sending

### Viewing Encryption
- Click the lock icon in the header
- Toggle between showing/hiding encrypted data
- See the actual encrypted ciphertext for each message

### Managing Keys
1. Click the settings icon (⚙️)
2. Available options:
   - **Clear History**: Delete all stored messages
   - **Reset Key**: Generate a new encryption key
   - **Export Key**: Copy key to clipboard
   - **Import Key**: Import a key from another device

### Error Handling
- Connection errors show in top-right notifications
- Failed encryption/decryption displays error messages
- Automatic reconnection on connection loss
- Input validation prevents empty messages

## 🧪 Testing

### Manual Testing
1. Open multiple browser tabs
2. Join with different usernames
3. Send messages between tabs
4. Test encryption toggle
5. Test key management features

### Test Scenarios
- ✅ Send/receive messages
- ✅ Multiple users online
- ✅ Typing indicators
- ✅ Connection loss/reconnection
- ✅ Message history persistence
- ✅ Key export/import
- ✅ Encryption visualization
- ✅ Error handling

## 🛠️ Development

### Available Scripts

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Start production server
npm start
```

## 📝 API Reference

### Socket.IO Events

#### Client → Server
- `user-joined` - User joins the chat
- `send-message` - Send encrypted message
- `typing` - User is typing

#### Server → Client
- `online-users` - List of online users
- `receive-message` - Receive encrypted message
- `typing` - Another user is typing
- `user-joined-notification` - User joined notification
- `user-left-notification` - User left notification

### Message Format
```typescript
{
  text: string,        // Encrypted message
  user: string,        // Username
  timestamp: string    // ISO timestamp
}
```

## 📄 License

MIT License - feel free to use this project for learning and development.

---

**⚠️ Security Disclaimer**: This application is for educational purposes. Do not use in production without implementing proper security measures as outlined in SECURITY.md.
