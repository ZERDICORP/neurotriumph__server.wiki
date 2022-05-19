## :busts_in_silhouette: User ~ _user_
```
id BIGINT NOT NULL UNIQUE AUTO_INCREMENT,
email VARCHAR(320) NOT NULL UNIQUE,
password_hash VARCHAR(64) NOT NULL,
confirmed TINYINY(1) NOT NULL DEFAULT 0
```

## :computer: NeuralNetwork ~ _neuralnetwork_
```
id BIGINT NOT NULL UNIQUE AUTO_INCREMENT,
owner_id BIGINT NOT NULL,
name VARCHAR(255) NOT NULL,
api_root VARCHAR(2048) NOT NULL,
api_secret VARCHAR(255) NOT NULL,
invalid_api TINYINY(1) NOT NULL DEFAULT 0,
active TINYINY(1) NOT NULL DEFAULT 1,
tests_passed INT NOT NULL DEFAULT 0,
tests_failed INT NOT NULL DEFAULT 0,
PRIMARY KEY (owner_id, name)
```