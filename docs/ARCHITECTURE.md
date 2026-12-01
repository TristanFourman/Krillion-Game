# Architecture

React/Vite runs in each browser. A persistent Node/Socket.IO service owns Puffer Party state. Browser clients send only names, room codes and answer text. The server determines turns, validates answers, awards points, advances the puffer, and enforces fuse deadlines.

Events: room:create, room:join, room:start, room:update, answer:submit, answer:accepted, timer:tick, fuse:burst.

Next: stable reconnect tokens, Redis adapter, PostgreSQL persistence, rate limits, broader answer bank and automated tests.