## :busts_in_silhouette: User ~ _users_
```
id BIGINT NOT NULL UNIQUE AUTO_INCREMENT,
email VARCHAR(320) NOT NULL UNIQUE,
password_hash VARCHAR(64) NOT NULL,
confirmed BOOLEAN NOT NULL DEFAULT false
```

## :computer: NeuralNetwork ~ _neuralnetworks_
```
id BIGINT NOT NULL UNIQUE AUTO_INCREMENT,
name VARCHAR(255) NOT NULL UNIQUE,
api_root VARCHAR(2048) NOT NULL,
active BOOLEAN NOT NULL DEFAULT true
```