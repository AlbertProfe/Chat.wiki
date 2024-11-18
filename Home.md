Welcome to the `chat-react-semantic` wiki!

# Abstract

The integration of the `AWS` backend with the **ReactJS** frontend with **WebSockets** forms a cohesive and efficient web application framework.

![image](https://github.com/AlbertProfe/Chat/assets/20115148/d788507e-beaf-48ce-b85a-bbfa1ebf2857)

# Code iterations

| Project Version | Commit |  Code Version | Commit |
| -- | -- | -- | -- |
| [project v0.0](https://github.com/AlbertProfe/Chat/wiki/v0.0-chat-create) | Create Vite React project, add dependencies, layout and CSS |     |   |
|  | create Vite React project |   [GitHub code v0.0.0](https://github.com/AlbertProfe/Chat/tree/a4ef78c46e9bbe6f5180db8bbb2b35cddd751b96)   |  [a4ef7](https://github.com/AlbertProfe/Chat/commit/a4ef78c46e9bbe6f5180db8bbb2b35cddd751b96) |
|  | add layout and dependencies |   [GitHub code v0.0.1]()   |  [8fc147](https://github.com/AlbertProfe/Chat/commit/8fc147d5370451aa3369d19a7bcc2f1a160277f7) |
|  | add `semantic` css **placeholder chat** |   [GitHub code v0.0.2](https://github.com/AlbertProfe/Chat/tree/d389c3eab1d561173a93620949d857733967cd46)   |  [d389c3](https://github.com/AlbertProfe/Chat/commit/d389c3eab1d561173a93620949d857733967cd46) |
| [project v0.1](https://github.com/AlbertProfe/Chat/wiki/v0.1-socket-provider) | Components and `SocketProvider.js` |      |   |
|  | `ChatSandBox` new domain and `SocketProvider.js` |   [GitHub code v0.1.0](https://github.com/AlbertProfe/Chat/tree/3da95ac0078e531013f20641cdb19ee4e56fec32)   |  [3da95a](https://github.com/AlbertProfe/Chat/commit/3da95ac0078e531013f20641cdb19ee4e56fec32)  |
|  |  `SocketProvider.js` and tree component **chat by component** |   [GitHub code v0.1.1](https://github.com/AlbertProfe/Chat/tree/20b2d7f04188ddbc96ca7a523ea9b17ed59726dd)   |  [20b2d7](https://github.com/AlbertProfe/Chat/commit/20b2d7f04188ddbc96ca7a523ea9b17ed59726dd)  |
|  |  `SocketProvider.js` and implementation of **fake-login** with socket actions |   [GitHub code v0.1.2](https://github.com/AlbertProfe/Chat/tree/81be51443b00fe505a13388b006bc4a3956ba1ee)   |  [81be514](https://github.com/AlbertProfe/Chat/commit/81be51443b00fe505a13388b006bc4a3956ba1ee)  |
|  |  `SocketProvider.js` and implementation of **chatInfo** with userId |   [GitHub code v0.1.3](https://github.com/AlbertProfe/Chat/tree/32ad18e5bb87fddd4287ae73ca1a248395ec7ff4)   |  [32ad18](https://github.com/AlbertProfe/Chat/commit/32ad18e5bb87fddd4287ae73ca1a248395ec7ff4)   |
|  |  `SocketProvider.js` and implementation of **coupled conversation** with socket actions |   [GitHub code v0.1.4](https://github.com/AlbertProfe/Chat/tree/b688b953c995299c6ee7f0f400b990b3969e8151)   |  [b688b95](https://github.com/AlbertProfe/Chat/commit/b688b953c995299c6ee7f0f400b990b3969e8151)  |
|  |  `SocketProvider.js` and implementation of **decoupled conversation & Semantic** with socket actions |   [GitHub code v0.1.5](https://github.com/AlbertProfe/Chat/tree/29390c7acc174fa1dc9c6be6aac645f15b60ffd9)   |  [29390c](https://github.com/AlbertProfe/Chat/commit/29390c7acc174fa1dc9c6be6aac645f15b60ffd9)  |
| [project v0.2](https://github.com/AlbertProfe/Chat/wiki/v0.2-fetch-contacts) | Fetch, display and select contacts & groups, `chatMenu.jsx` |      |   |
|  | Fetch `logged in` message & create `user` **literal Object** on `ChatRoom.jsx` |   [GitHub code v0.2.0](https://github.com/AlbertProfe/Chat/tree/59ffde9c2a7ebc893804af98baaee127eef9c7f4)   |  [59ffd](https://github.com/AlbertProfe/Chat/commit/59ffde9c2a7ebc893804af98baaee127eef9c7f4)  |
|  | Fetch & display **chats** on `ChatMenu.jsx` |   [GitHub code v0.2.1](https://github.com/AlbertProfe/Chat/tree/cb06cd9a3aed212483367b9c3b37c8dcd20dd82f)   |  [cb06c](https://github.com/AlbertProfe/Chat/commit/cb06cd9a3aed212483367b9c3b37c8dcd20dd82f)  |
|  | Select chat from chats, `selectChat` & `user` on `ContactsList.jsx` |   [GitHub code v0.2.2](https://github.com/AlbertProfe/Chat/tree/dcaa8de03a132bcbf34a97f6c35951de18caeb9a)   |  [dcaa8](https://github.com/AlbertProfe/Chat/commit/dcaa8de03a132bcbf34a97f6c35951de18caeb9a)  |
|  | **Set chat on sever AWS** connections table `activeConnectionsPool` by `login` websocket |   [GitHub code v0.2.3](https://github.com/AlbertProfe/Chat/tree/8205964abc46365a43764bcc1b11891746830d29)   |  [82059](https://github.com/AlbertProfe/Chat/commit/8205964abc46365a43764bcc1b11891746830d29)  |
|  | Saving `Conversation` to **Local Storage** |   [GitHub code v0.2.4](https://github.com/AlbertProfe/Chat/tree/6f71ae63d960d1a6c0a91220e676f1dee51cad0a)   |  [6f71ae](https://github.com/AlbertProfe/Chat/commit/6f71ae63d960d1a6c0a91220e676f1dee51cad0a)  |
| [project v0.3](https://github.com/AlbertProfe/Chat/wiki/v0.3-create-chat) | Create chat in `ChatMenu.jsx` & `CreateChat.jsx` |      |   |
|  |  Create chat and add contact **placeholders** in `ChatMenu.jsx` |   [GitHub code v0.3.0](https://github.com/AlbertProfe/Chat/tree/03523f82c90e92aa03a53b613c49a64e222499d6)   |  [03523f](https://github.com/AlbertProfe/Chat/commit/03523f82c90e92aa03a53b613c49a64e222499d6)  |
|  |  Create chat: `<Form />` in `CreateChat.jsx`   | [GitHub code v0.3.1.1](https://github.com/AlbertProfe/Chat/tree/b243d0695067bcd3b7ead0744d68bdb3f11367a9)   |  [b243d0](https://github.com/AlbertProfe/Chat/commit/b243d0695067bcd3b7ead0744d68bdb3f11367a9)  |
|  |  Create chat: `<Form />` with CSS in `CreateChat.jsx`   | [GitHub code v0.3.1.2](https://github.com/AlbertProfe/Chat/tree/d724058c44d444a35f62078ef639c20ba1cc4637)   |  [d7240](https://github.com/AlbertProfe/Chat/commit/d724058c44d444a35f62078ef639c20ba1cc4637)  |
|  |  Create chat `<Form />` with CSS in `CreateChat.jsx`   | [GitHub code v0.3.1.3](https://github.com/AlbertProfe/Chat/tree/cd461d25566feacc3db0708bb78e664559939874)   |  [cd461d](https://github.com/AlbertProfe/Chat/commit/cd461d25566feacc3db0708bb78e664559939874)  |
|  |  Create chat: **Avatar** in `CreateChat.jsx` with **S3 AWS** (API Rest or SDK)  | [GitHub code v0.3.2](https://github.com/AlbertProfe/Chat/tree/6bc5f0ecb1e32296378abb831fc066f6188134f5)   |  [6bc5f](https://github.com/AlbertProfe/Chat/commit/6bc5f0ecb1e32296378abb831fc066f6188134f5)  |
|  |  Create chat: **reducer CREATE_CHAT operation** `ChatMenu.jsx` with **send** websocket | [GitHub code v0.3.3]()   |  [todo]()  |

# Summary

> [!NOTE]
> This project is a React application created using Vite, with dependencies including:
> - Websockets to connect with AWS Server
> - Hooks: `useReducer`, `useState`, `useContext`
> - Semantic CSS

- Lab reference: [Lab#RE05-1](https://albertprofe.dev/reactjs/rjslab5-1.html)

## References

We are going to use this **[Lab#RE05-1](https://albertprofe.dev/reactjs/rjslab5-1.html)** _as a camp base_ from where develop new features:

- Lab reference: [Lab#RE05-1](https://albertprofe.dev/reactjs/rjslab5-1.html)
- Code [AWS Server](https://github.com/AlbertProfe/cifochat): Lambdas, DynamoDB, etc
- [Lab deployed](https://master.dj1bx5o7owp59.amplifyapp.com/chat) on Amplify AWS
- [GitHub code](https://github.com/AlbertProfe/mychat) React & SocketProvider


## New features

Before this new four features we **should populate the DynamoDB with fake contacts and fake conversations.**

![image](https://github.com/AlbertProfe/Chat/assets/20115148/4fea5671-dd31-4761-a6b5-edf4cc1be7da)


# How to execute

First at all, clone: 

```terminal
git clone AlbertProfe/chat
```

Then, install all dependencies:

```terminal
npm install
```



# Test

![image](https://github.com/AlbertProfe/Chat/assets/20115148/8e50d90f-4965-4184-be08-2b64c903bac6)


# AWS

AWS, Amazon Web Services, architecture as a server-side:

- Lambda
- DynamoDB
- API Gateway
- [Amazon CloudWatch](https://aws.amazon.com/cloudwatch/)
- [AWS Identity and Access Management](https://aws.amazon.com/iam/)

# WebSockets

> [!NOTE]
> WebSockets is a **communication protocol that enables real-time, bidirectional communication** between a client (usually a web browser) and a server. It provides a persistent connection that allows for efficient data exchange without the need for repeated HTTP requests.

WebSockets are particularly useful for applications that require instant updates, such as real-time chat applications, collaborative editing tools, and live data streaming.

In React, you can leverage the power of WebSockets by using libraries like Socket.IO or the native WebSocket API. These libraries enable you to establish a WebSocket connection, send and receive messages, and handle events for seamless real-time communication in your React applications.

# CSS

## Semantic UI React

Principles:

- No animation dependencies
- Simple declarative component APIs vs brittle HTML markup
- Complete keyboard support
- Complete SUI component definition support
- Completely documented
- Completely tested
- Accessible

```
npm i semantic-ui-react
```
- [npm semantic-ui-react](https://www.npmjs.com/package/semantic-ui-react)
- [Semantic UI React The official Semantic-UI-React integration.](https://react.semantic-ui.com/)

## shadcn UI

- [shadcn/ui Build your component library](https://ui.shadcn.com/)


![image](https://github.com/AlbertProfe/Chat/assets/20115148/2de91a3d-faff-4c36-bef9-67ee755cd24d)

- [Shadcn Chat](https://www.builtatlightspeed.com/theme/jakobhoeg-shadcn-chat)


# mongoDB

- [Querying MongoDB in the Browser with React and the Web SDK](https://www.mongodb.com/developer/products/atlas/querying-mongodb-browser-realm-react/)
- [realm-web-example](https://github.com/mongodb-developer/realm-web-example/tree/master)
