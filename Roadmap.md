## Version 3 
### Typescript migration 
- [ ] Migrate to Typescript
- [ ] Optionally [prefer IPv6 addresses](https://github.com/bbc/http-transport/issues/30)

### Middlware 
- [ ] Consider making `toError` an optional default middleware

### General maintenance and improvements
- [x] Patch security issues
- [ ] Review documentation. Add more runnable examples and ensure all features are fully documented. 

## Version 4
- [ ] Add Rest interface
- [ ] Consider response object to be compatible with a Node Http response objects interface (needs analysis) 
- [ ] Consider switching default http client (currently `request`) or write additional `Transports` supporting alternative clients. [Request is now in maintenance mode](https://github.com/request/request/issues/3142)