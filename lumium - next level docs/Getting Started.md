# Getting Started

# Getting the source

```bash
git clone https://github.com/d3psi/lumium
```

# External dependencies

Install the following dependencies:

- [rustup](https://rustup.rs)
- [wasm-pack](https://rustwasm.github.io/wasm-pack/installer/)
- [nvm](https://github.com/nvm-sh/nvm#installing-and-updating)

# Installing dependencies

The following dependencies must be installed:

- nodejs
- postgresql

```bash
npm install --global yarn
```

# Use node version 16 or above

```bash
nvm install 16
nvm use 16
```

# Installing dependencies

Run in `./lumium` directory (repository root directory):

```bash
yarn install
```

# Setup database and test database

```bash
sudo service postgresql start
sudo -u postgres psql
CREATE ROLE development WITH LOGIN ENCRYPTED PASSWORD 'development';
CREATE DATABASE lumium WITH OWNER development;
CREATE DATABASE lumium_test WITH OWNER development;
exit
```

# Start application

Run in `./lumium` directory

```bash
yarn run dev
```