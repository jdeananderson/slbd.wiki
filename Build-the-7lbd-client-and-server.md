## How to Build the Server and Client Web Code

### 1. Gather Required Files

- `7lbd_server.js`
- `7lbd_client.js`
- `index.html`
- JavaScript files from the Guacamole client project.

### 2. Project Setup

```bash
mkdir -p public/js/guacamole
```

- Place `index.html` in the `public` directory.
- Place `7lbd_server.js` in the root of your project.
- Place `7lbd_client.js` in `public/js/`.

### 3. Download Guacamole Client JS Files

- Download from [Apache Guacamole Website](https://guacamole.apache.org/).
- Copy the required JS files into `public/js/guacamole`.

### 4. Install Node Modules

- Initialize the project:

  ```bash
  npm init -y
  ```

- Install required packages:

  ```bash
  npm install express http guacamole-lite crypto path fs
  ```

### 5. Test the Code

- Ensure all modules are installed.
- Run `7lbd_server.js` and verify functionality.
