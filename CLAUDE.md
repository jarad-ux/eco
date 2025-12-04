# CLAUDE.md - AI Assistant Guide for ECO Platform

## Project Overview

**ECO** is an energy efficiency intelligence platform designed to help monitor, analyze, and optimize energy consumption patterns.

### Repository Status
- **Type**: Greenfield project (early stage)
- **Main Branch**: Not yet configured
- **Current State**: Initial setup phase

---

## Repository Structure

### Proposed Directory Structure
As this project grows, follow this organizational pattern:

```
eco/
├── src/                    # Source code
│   ├── api/               # API endpoints and routes
│   ├── services/          # Business logic and services
│   ├── models/            # Data models and schemas
│   ├── utils/             # Utility functions and helpers
│   ├── config/            # Configuration files
│   └── types/             # TypeScript type definitions (if TS)
├── tests/                 # Test files
│   ├── unit/             # Unit tests
│   ├── integration/      # Integration tests
│   └── e2e/              # End-to-end tests
├── docs/                  # Documentation
├── scripts/              # Build and deployment scripts
├── .github/              # GitHub workflows and templates
└── README.md             # Project documentation
```

---

## Technology Stack

### To Be Determined
When establishing the technology stack, document:
- **Backend**: Framework, runtime, database
- **Frontend**: Framework, build tools
- **Infrastructure**: Hosting, CI/CD, monitoring
- **Testing**: Test frameworks and coverage requirements

---

## Development Workflows

### Branch Strategy

1. **Feature Branches**: Use descriptive names
   - Format: `feature/<description>`
   - Example: `feature/energy-monitoring-api`

2. **Bug Fixes**:
   - Format: `fix/<description>`
   - Example: `fix/data-validation-error`

3. **Claude-specific Branches**:
   - Format: `claude/claude-md-<session-id>`
   - These are automatically created for AI assistant sessions

### Commit Conventions

Follow conventional commit format:
```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `test`: Adding or updating tests
- `refactor`: Code refactoring
- `perf`: Performance improvements
- `chore`: Maintenance tasks
- `ci`: CI/CD changes

**Examples:**
```
feat(api): add energy consumption endpoint
fix(db): resolve connection pool timeout
docs: update API documentation
test(services): add unit tests for analytics service
```

---

## Code Quality Standards

### General Principles

1. **Clarity over Cleverness**: Write code that is easy to understand
2. **Minimal Viable Complexity**: Avoid over-engineering
3. **Security First**: Always validate inputs and sanitize outputs
4. **Error Handling**: Implement proper error handling at boundaries
5. **Documentation**: Document why, not what (code should be self-documenting)

### Security Considerations

For an energy intelligence platform handling potentially sensitive consumption data:

- ✅ Validate all user inputs
- ✅ Use parameterized queries to prevent SQL injection
- ✅ Implement proper authentication and authorization
- ✅ Encrypt sensitive data in transit and at rest
- ✅ Log security events appropriately
- ✅ Keep dependencies updated
- ❌ Never commit secrets, API keys, or credentials
- ❌ Avoid exposing internal system details in error messages

### Code Review Checklist

Before committing:
- [ ] Code follows project style guidelines
- [ ] No security vulnerabilities introduced
- [ ] Tests are passing
- [ ] Documentation is updated
- [ ] No debugging code or console logs
- [ ] Error handling is appropriate
- [ ] Performance implications considered

---

## Testing Strategy

### Test Coverage Goals
- Unit Tests: Critical business logic and utilities
- Integration Tests: API endpoints and database operations
- E2E Tests: Critical user workflows

### Testing Principles
1. Test behavior, not implementation
2. Write tests for edge cases and error conditions
3. Keep tests simple and focused
4. Use descriptive test names
5. Mock external dependencies

---

## Energy Efficiency Domain Knowledge

### Key Concepts
When working with energy data, be aware of:

1. **Metrics**:
   - Power (W, kW, MW): Rate of energy consumption
   - Energy (Wh, kWh, MWh): Total consumption over time
   - Demand (kW): Peak power usage
   - Load Factor: Ratio of average to peak demand

2. **Data Characteristics**:
   - Time-series data with regular intervals
   - Seasonal patterns and trends
   - Anomaly detection importance
   - Real-time vs. historical data

3. **Common Features**:
   - Usage monitoring and tracking
   - Baseline establishment
   - Anomaly detection
   - Forecasting and prediction
   - Recommendations and optimization
   - Reporting and visualization

---

## API Design Guidelines

### RESTful Conventions
- Use proper HTTP methods (GET, POST, PUT, DELETE, PATCH)
- Return appropriate status codes
- Use consistent URL patterns
- Version your API (`/api/v1/...`)

### Response Format
```json
{
  "success": true,
  "data": {},
  "meta": {
    "timestamp": "2025-12-04T00:00:00Z",
    "version": "1.0"
  }
}
```

### Error Format
```json
{
  "success": false,
  "error": {
    "code": "INVALID_INPUT",
    "message": "Human-readable error message",
    "details": {}
  }
}
```

---

## Database Conventions

### Schema Design
- Use snake_case for table and column names
- Include timestamps (created_at, updated_at)
- Use appropriate indexes for query performance
- Document schema changes in migrations

### Time-Series Data
Consider specialized storage for energy consumption data:
- Partition by time ranges
- Use appropriate aggregation strategies
- Implement data retention policies
- Optimize for time-range queries

---

## Environment Configuration

### Environment Variables
Store configuration in environment variables:
```
# Application
NODE_ENV=development
PORT=3000
LOG_LEVEL=info

# Database
DATABASE_URL=postgresql://...
DATABASE_POOL_SIZE=10

# External Services
API_KEY=...
```

### Configuration Files
- Use `.env.example` for documentation
- Never commit `.env` files
- Validate required environment variables on startup

---

## Documentation Standards

### Code Comments
- Use comments to explain WHY, not WHAT
- Document complex algorithms or business logic
- Keep comments up-to-date with code changes

### API Documentation
- Document all endpoints with:
  - Description and purpose
  - Request parameters and body
  - Response format and status codes
  - Example requests and responses
  - Authentication requirements

### README Updates
Keep README.md current with:
- Project description
- Setup instructions
- Running locally
- Testing procedures
- Deployment process
- Contributing guidelines

---

## AI Assistant Specific Guidelines

### When Working on This Project

1. **Always Read Before Modifying**: Never propose changes to code you haven't read

2. **Use Todo Lists**: For multi-step tasks, use TodoWrite to track progress

3. **Incremental Development**:
   - Break large features into small, testable chunks
   - Commit frequently with clear messages
   - Push to the designated branch

4. **Context Gathering**:
   - Use the Explore agent for understanding codebase structure
   - Read relevant files before making changes
   - Check existing patterns and conventions

5. **Security Mindset**:
   - Validate inputs at boundaries
   - Avoid common vulnerabilities (OWASP Top 10)
   - Don't expose sensitive information
   - Review dependencies for security issues

6. **Testing First**:
   - Understand existing test patterns
   - Write tests for new features
   - Ensure tests pass before committing
   - Don't skip test failures

7. **Don't Over-Engineer**:
   - Implement what's requested
   - Avoid premature abstraction
   - Don't add "nice to have" features
   - Keep it simple and maintainable

### Branch Management
- Develop on: `claude/claude-md-<session-id>-<unique-id>`
- Always push to the correct branch
- Create PRs against main branch when ready
- Include comprehensive PR descriptions

### Commit Workflow
1. Review changes with `git status` and `git diff`
2. Stage relevant files
3. Write clear, conventional commit messages
4. Check commit with `git log`
5. Push to remote with `git push -u origin <branch-name>`

---

## Performance Considerations

### For Energy Data Platform
- Optimize queries for time-series data
- Implement caching for frequently accessed data
- Use pagination for large datasets
- Consider data aggregation strategies
- Monitor API response times
- Optimize database indexes

---

## Monitoring and Logging

### Logging Strategy
- Use structured logging (JSON format)
- Include correlation IDs for tracing
- Log levels: ERROR, WARN, INFO, DEBUG
- Never log sensitive information
- Implement log rotation

### Metrics to Track
- API response times
- Error rates
- Database query performance
- Data processing throughput
- System resource usage

---

## Future Considerations

### Scalability
- Design for horizontal scaling
- Use stateless services where possible
- Implement proper caching strategies
- Consider message queues for async processing

### Data Privacy
- Implement data anonymization where needed
- Follow GDPR/privacy regulations
- Document data retention policies
- Secure PII appropriately

### Integration Points
- Third-party energy data sources
- Smart meter integrations
- Weather data APIs
- Building management systems

---

## Resources and References

### Energy Efficiency Standards
- ISO 50001: Energy Management Systems
- ASHRAE standards for building energy
- Energy Star portfolio manager

### Development Resources
- Project Documentation: `docs/`
- API Documentation: To be added
- Architecture Diagrams: To be added

---

## Changelog

### 2025-12-04
- Initial CLAUDE.md creation
- Established project conventions
- Defined directory structure
- Set code quality standards

---

## Questions or Issues?

For questions about this codebase or these guidelines:
1. Check existing documentation in `docs/`
2. Review similar implementations in the codebase
3. Ask for clarification before implementing uncertain features
4. Update this file when new patterns emerge

**Last Updated**: 2025-12-04
**Maintainer**: Development Team
