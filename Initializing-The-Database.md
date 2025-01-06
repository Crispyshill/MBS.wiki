# Initializing The Database

This project uses PostgreSQL database. This page contains the DDL necessary.

1. `CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    externalid UUID NOT NULL DEFAULT gen_random_uuid(), 
    email VARCHAR(50) UNIQUE NOT NULL,  
    password_hash VARCHAR(100) NOT NULL, 
    firstname VARCHAR(50),
    lastname VARCHAR(50),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT unique_public_id UNIQUE (publicId) 
);`



2. `CREATE TABLE challenges (
        id SERIAL PRIMARY KEY,
        name varchar(50) NOT NULL,
        description varchar(250) NOT NULL,
        points int NOT NULL,
        startDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
        endDate TIMESTAMP
)`


3. `CREATE TABLE usersChallenges (
    id SERIAL PRIMARY KEY,
    userId INT NOT NULL,
    challengeId INT NOT NULL,
    isCompleted BOOLEAN NOT NULL DEFAULT FALSE,
    completedDate TIMESTAMP DEFAULT NULL,
    CONSTRAINT fk_user FOREIGN KEY (userId) REFERENCES users(id) ON DELETE CASCADE,
    CONSTRAINT fk_challenge FOREIGN KEY (challengeId) REFERENCES challenges(id) ON DELETE CASCADE
)`