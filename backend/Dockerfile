FROM node:18-alpine
WORKDIR /app
RUN echo 'const express = require("express"); const app = express(); const port = 5000; app.get("/", (req, res) => { res.json({ message: "Backend API is running!" }); }); app.listen(port, () => { console.log(`Backend listening on port ${port}`); });' > server.js
RUN apk add --no-cache npm && npm install express
EXPOSE 5000
CMD ["node", "server.js"]
