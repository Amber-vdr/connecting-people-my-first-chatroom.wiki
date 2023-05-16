Ik ben begonnen met de deeltaak door Justus zijn code te kopiëren en te plakken in mijn eigen repository. Hierdoor had ik een werkende chatroom kunnen maken in de stijl van de opdrachtgever. Ik zal hieronder de code laten zien wat is gebruikt, met uitleg erbij:

Deze code importeert de vereiste modules en classes voor het opzetten van een Socket.IO-server met behulp van Express en HTTP.
```js
import * as path from 'path'

import { Server } from 'socket.io'
import { createServer } from 'http'
import express from 'express'
```

Deze code initialiseert en configureert de Express-applicatie, maakt een HTTP-server aan en installeert een Socket.IO-server
```js
const app = express()
const http = createServer(app)
const ioServer = new Server(http)
const port = process.env.PORT || 8000
```

Dit definieert een Express-middleware die wordt gebruikt om statische bestanden te serveren. Hiermee wordt de inhoud van de public-map beschikbaar gemaakt op de webserver. Dit kan bijvoorbeeld worden gebruikt om HTML, CSS en JavaScript-bestanden aan de client te leveren.
```js
app.use(express.static(path.resolve('public')))
```

Deze code stelt een Socket.IO-server in en behandelt de gebeurtenissen die optreden wanneer gebruikers verbinding maken, berichten verzenden en de verbinding verbreken. Het maakt ook gebruik van Express om statische bestanden te serveren.
```js
// Start de socket.io server op
ioServer.on('connection', (client) => {
  // Log de connectie naar console
  console.log(`user ${client.id} connected`)

  // Luister naar een message van een gebruiker
  client.on('message', (message) => {
    // Log het ontvangen bericht
    console.log(`user ${client.id} sent message: $ {message}`)

    // Verstuur het bericht naar alle clients
    ioServer.emit('message', message)
  })

  // Luister naar een disconnect van een gebruiker
  client.on('disconnect', () => {
    // Log de disconnect
    console.log(`user ${client.id} disconnected`)
  })
```