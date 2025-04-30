# Getting Started

To get started with **BanglaHire** on your local machine, follow these steps:

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/Learnathon-By-Geeky-Solutions/bladerunners
   cd bladerunners

2. **Set Up Environment Variables**:

    Copy and configure _.env_ for backend and _.env.local_ for frontend.

3. **Install Backend Dependencies**:
    ```bash
    docker-compose run --build --rm backend composer install --prefer-dist --no-scripts --no-dev
    
4. **Generate Application Key**:
```bash
docker-compose run --build --rm backend php artisan key:generate --force
```
5. **Migrate Database and Seed Initial Data**:
```bash
docker-compose run --build --rm backend php artisan migrate:fresh --seed
```
6. **Install Frontend Dependencies**:
```bash
docker-compose run --build --rm frontend npm install
```
7. **Run Docker Services**:
```bash
docker-compose up --build --remove-orphans
```