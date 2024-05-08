# myChat docs

## Architecture

![image](https://github.com/AlbertProfe/Chat/assets/20115148/5b441aaf-d73d-4774-bb70-b09fe662e32f)

Lab reference: [Lab#RE05-1](https://albertprofe.dev/reactjs/rjslab5-1.html)

### WSS endpoint server

![image](https://github.com/AlbertProfe/Chat/assets/20115148/f187b7d1-f60b-4c24-805f-8f101d046ded)

test it at: [WebSocketKing](https://websocketking.com/)

![image](https://github.com/AlbertProfe/Chat/assets/20115148/357ecbf6-1f3f-483c-9ac7-1e561f3ddde7)


### Routes & Websocket format

login & conversation

```json
{

   "action": "login",
   "chatId": "DEVOPS",
   "userId": "albert"
 
}
```

```json
{

   "action": "conversation",
   "time": "09/Jun/2023:09:14:19 +0000",
   "chatId": "DEVOPS",
   "userId": "albert",
   "text": "I love DEVOPS"

}
```

# React

## Install

```
$ node -v
$ npm create vite@latest myChat
$ npm install react-router-dom
```

## Component tree

```bash
├── src
│   ├── APIcommunication
│   │   ├── SocketProvider.js
│   ├── layout
│   │   ├── Footer.jsx
│   │   ├── Header.jsx
│   │   ├── Layout.jsx
│   ├── chat
│   │   ├── MyChat.jsx
│   │   ├── Login.jsx
│   │   ├── Conversation.jsx
│   │   ├── ConversationDetail.jsx
│   ├── home
│   │   ├── Home.jsx
│   ├── App.css
│   ├── App.jsx
│   ├── index.js
│   ├── main.jsx
├── public
├── node_modules
├── package.json
├── package-lock.json
└── .gitignore
```

## Components

### Layout

```jsx
export default function Footer() {

    return (
      <>
        <footer >
          <p>Powered by <a  href="https://www.react.dev" 
                            title="React"
                            target="_blank"
                            rel="noreferrer">React development</a></p>
        </footer>
      </>
    );
}
```

```jsx
export default function Header() {
  return (
    <>
      <header>
        <div>
          <h1 >myChat</h1>
        </div>
      </header>
    </>
  );
}
```

```jsx
import Footer from './Footer.jsx'
import Header from "./Header.jsx";
import { Outlet, Link } from "react-router-dom";

export default function Layout () {

  return (
    <>
      <nav>
        <div>
          <Header />
        </div>
        <div >
          <Link to="/home">Home</Link>
          <br/>
          <Link to="/mychat">myChat</Link>
          <br />
          <br />
        </div>
      </nav>

      <div style={{ width: "80%" }}>
        <Outlet />
      </div>

      <div>
        <Footer />
      </div>
    </>
  );
}
```

### main.jsx

```jsx
import { DataSimulations } from "./APICommunication/SocketProvider.js";
import ReactDOM from 'react-dom/client'
import App from './App.jsx'
import './App.css'

ReactDOM.createRoot(document.getElementById("root")).render(
  <SocketProvider>
    <App />
  </SocketProvider>
);
```

### App.jsx

```jsx
import { BrowserRouter, Routes, Route } from "react-router-dom";
import Layout from "./layout/Layout";
import Home from "./home/Home";
import MyChat from "./myChat/MyChat";

export default function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Layout />}>
          <Route index element={<Home />} />
          <Route path="home" element={<Home />} />
          <Route path="myChat" element={<MyChat />} />
          <Route path="*" element={<Home />} />
        </Route>
      </Routes>
    </BrowserRouter>
  );
}
```
