# TODO: Optimize Serverless Functions for Vercel Hobby Plan

## Completed Tasks
- [x] Convert api/admin.js to serverless function
- [x] Convert api/chat.js to serverless function
- [x] Convert api/payments.js to serverless function
- [x] Update vercel.json to remove catch-all route
- [x] Test the converted functions
- [x] Deprecate combined auth.js and projects.js files to reduce function count
- [x] Update vercel.json with function configuration

## Current Function Count: 11 (within Hobby plan limit of 12)
- api/admin.js (1)
- api/chat.js (1)
- api/payments.js (1)
- api/index.js (1)
- api/auth/change-password.js (1)
- api/auth/login.js (1)
- api/auth/me.js (1)
- api/auth/profile.js (1)
- api/auth/register.js (1)
- api/projects/[id].js (1)
- api/projects/index.js (1)

## Notes
- Deprecated api/auth.js and api/projects.js to reduce from 13 to 11 functions
- All functions are now properly configured for Vercel serverless deployment
- Hobby plan limit is 12 functions, so there's 1 spare for future additions
