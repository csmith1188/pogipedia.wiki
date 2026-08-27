# Website Setup Guide

This guide walks you through setting up the website locally, installing its dependencies, configuring the environment variables, and building the React frontend.

## Prerequisites

Before starting, make sure you have:

* [ ] **Node.js** installed
* [ ] **npm** installed
* [ ] A copy of the project repository
* [ ] Your computer's local IP address

You can check that Node.js and npm are installed with:

```bash
node -v
npm -v
```

---

## 1. Install Dependencies

Open a terminal in the **root directory of the project**.

Run:

```bash
npm i
```

This installs the project's required Node.js packages.

---

## 2. Initialize the Database

If the database has not already been initialized, run:

```bash
npm init db
```

> **Note:** You only need to do this if the database has not already been initialized.

---

## 3. Create the Root `.env` File

You need to create an environment configuration file in the **root directory of the project**.

The folder structure should look something like this:

```text
Project/
├── React/
├── ...
├── package.json
└── .env
```

Create a file named:

```text
.env
```

Add the following:

```env
AUTH_URL='http://formbar.yorktechapps.com/oauth'
THIS_URL='http://YOUR_IP:3000/login'
```

Replace `YOUR_IP` with the local IP address of the computer running the website.

For example:

```env
AUTH_URL='http://formbar.yorktechapps.com/oauth'
THIS_URL='http://192.168.1.100:3000/login'
```

### Finding Your IP Address

On Windows, open Command Prompt and run:

```cmd
ipconfig
```

Look for the **IPv4 Address** of your active network connection.

For example:

```text
IPv4 Address. . . . . . . . . . . : 192.168.1.100
```

Use that address in `THIS_URL`.

---

## 4. Create the React `.env` File

The React frontend needs its own `.env` file.

Create another `.env` file **directly inside the `React` folder**:

```text
Project/
├── React/
│   ├── .env
│   └── ...
├── .env
└── ...
```

Inside `React/.env`, add:

```env
VITE_API_URL="http://YOUR_IP:3000"
```

Replace `YOUR_IP` with the same IP address you used in the root `.env`.

For example:

```env
VITE_API_URL="http://192.168.1.100:3000"
```

> **Important:** There are **two separate `.env` files**. One is in the project root, and the other is inside the `React` folder.

---

## 5. Build the React Frontend

Whenever you make changes to the React frontend, you must build it before those changes will be used by the website.

From the project root, run:

```bash
cd React
npm run build
cd ..
```

### What These Commands Do

1. `cd React`
   Moves into the React frontend directory.

2. `npm run build`
   Builds the React application.

3. `cd ..`
   Returns you to the project's root directory.

### Important

**Every time you edit the React code, run the build again:**

```bash
cd React
npm run build
cd ..
```

---

## 6. Start the Website

After completing the setup and building React, start the website using the project's normal start command.

If the project uses the standard npm start script:

```bash
node app
```

If the repository has a different start command, check the `scripts` section of `package.json`.

For example:

```json
{
  "scripts": {
    "start": "...",
    "build": "..."
  }
}
```

---

## 7. Access the Website

Once the server is running, the website should be available at:

```text
http://YOUR_IP:3000
```

For example:

```text
http://192.168.1.100:3000
```

You can access this address from the computer running the server.

If another device is connected to the same network, it may also be able to access the website using the server computer's local IP address.