nestjs-mercurius

Use [Mercurius GraphQL](https://github.com/mercurius-js/mercurius) with [NestJs framework](https://nestjs.com/)

# Installation

### Install required dependencies
```bash
npm i fastify mercurius @nestjs/platform-fastify @nestjs/graphql
```

### Install nestjs-mercurius
```bash
npm i nestjs-mercurius
```

### Install optional dependencies
Use Altair as client GraphQL IDE
```bash 
npm i altair-fastify-plugin
```
Support GraphQL Uploads
```bash
npm i mercurius-upload
```

# Usage

This module is an extension of the official `@nestjs/graphql` module, type definitions and resolvers works exactly in the same way (decorator has to be imported from `@nestjs/graphql`)
This wiki will cover only the features that differentiates from the official Nestjs module

