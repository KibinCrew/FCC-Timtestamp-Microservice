# Timestamp Microservice

## Overview

This is a simple Node.js REST API microservice that converts timestamps between different formats. Built as part of the freeCodeCamp APIs and Microservices curriculum, it accepts date strings or Unix timestamps and returns JSON responses containing both Unix timestamp and UTC string representations. The service is designed to be lightweight, stateless, and focused on a single responsibility: timestamp conversion.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Backend Architecture
- **Framework**: Express.js for lightweight HTTP server and routing
- **API Design**: RESTful endpoints following microservice patterns
- **Middleware Stack**: 
  - CORS middleware for cross-origin requests (required for freeCodeCamp testing)
  - Static file serving for frontend assets
- **Response Format**: JSON-only API responses for consistent data exchange

### Application Structure
- **Single Entry Point**: `index.js` contains all server logic and routing
- **Static Assets**: Public directory serves CSS and any frontend resources
- **View Layer**: Simple HTML interface demonstrating API usage
- **No Database**: Stateless design with no persistent data storage

### API Endpoints
- **Root Route**: Serves documentation HTML page
- **Health Check**: `/api/hello` endpoint for basic API testing
- **Timestamp Conversion**: Planned `/api/:date?` endpoint for main functionality

### Error Handling
- Basic Express error handling
- CORS configuration for legacy browser compatibility
- Environment-based port configuration with fallback

## External Dependencies

### Core Dependencies
- **express** (^4.12.4): Web framework for Node.js
- **cors** (^2.8.0): Cross-Origin Resource Sharing middleware

### Development Environment
- **Node.js**: Runtime environment
- **npm**: Package management

### External Services
- **freeCodeCamp Testing Suite**: Remote API testing requirements
- **Port Configuration**: Environment variable support for deployment platforms

The architecture prioritizes simplicity and single-purpose functionality, making it easy to deploy as a standalone microservice or integrate into larger systems.