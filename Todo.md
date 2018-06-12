## What needs to be done

### Refactoring
- Put utilities into separate files(i.e. logging, http)
- Reduce amount of code: remove redundant expressions
- Write to slack channels via decorators(if possible), or any other methods, rather than just putting in the handler

### Testing
- Testing environment(`tests` directory)
- Add tests to existing services
- Mocking 

### CI / CD Environment
- Environment setup: `development` and `production`, respectively
- Drop docker in deploying phase, since it takes tremendous amount of times.
- Auto-deployment setup
- Deployment script, either shell script, python script, or javascript
