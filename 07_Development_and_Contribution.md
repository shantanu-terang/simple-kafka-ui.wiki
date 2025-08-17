# Development & Contribution

Welcome to Simple Kafka UI development! This guide helps you set up a development environment and contribute to the project.

## Development Setup

### Prerequisites
- Node.js 22+ (LTS recommended)
- Docker and Docker Compose
- Git
- Your favorite code editor (VS Code recommended)

### Local Development Environment

```bash
# Clone the repository
git clone https://github.com/shantanu-terang/simple-kafka-ui.git
cd simple-kafka-ui

# Checkout development branch
git checkout -b feature/your-feature-name

# Start development environment
docker compose -f docker-compose.dev.yml up
```

This provides:
- **Frontend**: http://localhost:5173 (Vite dev server)
- **Backend**: http://localhost:3000 (Express with nodemon)
- **Kafka Stack**: Complete local Kafka setup for testing

### Manual Development Setup

If you prefer running components individually:

```bash
# Backend setup
cd src/backend
npm install
npm run dev

# Frontend setup (in new terminal)
cd src/frontend  
npm install
npm run dev
```

## Project Structure

```
simple-kafka-ui/
├── src/
│   ├── backend/              # Node.js/Express backend
│   │   ├── src/
│   │   │   ├── controllers/  # API and Socket controllers
│   │   │   ├── helpers/      # Kafka utilities and workers
│   │   │   └── routes/       # Express route definitions
│   │   ├── index.js          # Application entry point
│   │   └── package.json      # Backend dependencies
│   └── frontend/             # React/TypeScript frontend
│       ├── src/
│       │   ├── components/   # React components
│       │   ├── hooks/        # Custom React hooks
│       │   ├── utils/        # Utilities and helpers
│       │   └── App.tsx       # Main application component
│       └── package.json      # Frontend dependencies
├── docker-compose.yml        # Production compose
├── docker-compose.dev.yml    # Development compose
├── Dockerfile               # Multi-stage production build
└── config.json             # Kafka connection config
```

## Technology Stack

### Backend Technologies
- **Express.js**: Web application framework
- **KafkaJS**: Pure JavaScript Kafka client
- **Socket.IO**: Real-time bidirectional communication
- **Moment.js**: Date/time manipulation

### Frontend Technologies  
- **React 19**: UI library with latest features
- **TypeScript**: Type-safe JavaScript
- **Vite**: Fast build tool and dev server
- **Zustand**: Lightweight state management
- **Fuse.js**: Fuzzy search functionality
- **React Toastify**: Toast notifications

## Development Workflow

### Creating a Feature
1. **Fork** the repository on GitHub
2. **Clone** your fork locally
3. **Create** a feature branch: `git checkout -b feature/awesome-feature`
4. **Develop** your feature with tests
5. **Commit** your changes with clear messages
6. **Push** to your fork: `git push origin feature/awesome-feature`
7. **Create** a Pull Request to the main repository

### Code Style Guidelines

#### Backend (Node.js)
```javascript
// Use camelCase for variables and functions
const kafkaController = new KafkaController();

// Use PascalCase for classes
class SocketHandler {
  constructor(socket, io) {
    this.socket = socket;
    this.io = io;
  }
}

// Use arrow functions for short functions
const sendMessage = async (topic, data) => {
  // Implementation
};
```

#### Frontend (React/TypeScript)
```typescript
// Use PascalCase for components
const MessageTable: React.FC<Props> = ({ messages, onSelect }) => {
  return <div>{/* Component JSX */}</div>;
};

// Use camelCase for hooks and utilities
const useTopicHook = () => {
  // Hook implementation
};

// Use proper TypeScript types
interface MessageType {
  offset: number;
  partition: number;
  timestamp: string;
  value: string;
}
```

### Testing

#### Backend Testing
```bash
cd src/backend
npm test                    # Run all tests
npm run test:watch         # Watch mode
npm run test:coverage      # Coverage report
```

#### Frontend Testing
```bash
cd src/frontend
npm test                   # Run tests
npm run test:ui           # Interactive test UI
npm run test:coverage     # Coverage report
```

#### Integration Testing
```bash
# Full stack testing
docker compose -f docker-compose.test.yml up
```

## API Development

### Adding New Endpoints

1. **Create Controller** in `src/backend/src/controllers/api/`
2. **Add Routes** in `src/backend/src/routes/api.js`
3. **Update Frontend** utilities in `src/frontend/src/utils/`

Example new endpoint:
```javascript
// Backend controller
class TopicController {
  async deleteTopic(req, res) {
    try {
      const result = await deleteTopic(req.params.topic);
      res.json({ success: true, result });
    } catch (error) {
      res.status(500).json({ success: false, error: error.message });
    }
  }
}

// Frontend utility
export const deleteTopic = async (topicName: string) => {
  const response = await fetch(`/api/topics/${topicName}`, {
    method: 'DELETE'
  });
  return response.json();
};
```

### Socket.IO Events

Adding real-time features:

```javascript
// Backend socket handler
socket.on('custom_event', (data) => {
  // Process data
  io.emit('custom_response', processedData);
});

// Frontend socket usage
socket.emit('custom_event', data);
socket.on('custom_response', (data) => {
  // Handle response
});
```

## Frontend Development

### Component Structure
```typescript
interface Props {
  // Define component props
}

const MyComponent: React.FC<Props> = ({ prop1, prop2 }) => {
  // Hooks
  const [state, setState] = useState();
  
  // Event handlers  
  const handleClick = () => {
    // Handle click
  };
  
  // Effects
  useEffect(() => {
    // Side effects
  }, []);
  
  return (
    <div>
      {/* JSX */}
    </div>
  );
};
```

### State Management
Using Zustand for global state:

```typescript
interface AppState {
  topics: Topic[];
  selectedTopic: Topic | null;
  setTopics: (topics: Topic[]) => void;
  setSelectedTopic: (topic: Topic) => void;
}

export const useAppStore = create<AppState>((set) => ({
  topics: [],
  selectedTopic: null,
  setTopics: (topics) => set({ topics }),
  setSelectedTopic: (selectedTopic) => set({ selectedTopic }),
}));
```

## Common Development Tasks

### Adding New Features
1. Design the feature interface
2. Implement backend API endpoints
3. Create frontend components
4. Add real-time functionality if needed
5. Write tests for all components
6. Update documentation

### Debugging
- **Backend**: Use `console.log` or Node.js debugger
- **Frontend**: Browser DevTools and React DevTools
- **Network**: Monitor Network tab for API calls
- **Real-time**: Check WebSocket connections in DevTools

### Performance Optimization
- **Backend**: Profile with Node.js profiler
- **Frontend**: Use React DevTools Profiler
- **Database**: Monitor Kafka connection metrics
- **Network**: Optimize API response sizes

## Pull Request Guidelines

### PR Checklist
- [ ] Feature works in development environment
- [ ] Tests pass for both frontend and backend  
- [ ] Code follows project style guidelines
- [ ] Documentation updated if needed
- [ ] No breaking changes (or clearly documented)
- [ ] Screenshots included for UI changes

### PR Description Template
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature  
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manual testing completed

## Screenshots (if applicable)
Include before/after screenshots for UI changes
```

## Release Process

1. **Version Bump**: Update package.json versions
2. **Changelog**: Update CHANGELOG.md with new features/fixes
3. **Tag Release**: Create Git tag with version number
4. **Docker Build**: CI automatically builds and pushes Docker images
5. **GitHub Release**: Create release notes on GitHub

## Getting Help

- **GitHub Issues**: Report bugs and request features
- **GitHub Discussions**: Ask questions and share ideas
- **Code Review**: All PRs receive thorough code review
- **Documentation**: Keep this wiki updated with changes

Thank you for contributing to Simple Kafka UI! 🎉