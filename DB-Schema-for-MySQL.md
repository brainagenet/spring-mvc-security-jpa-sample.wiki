DB Schema

```sql
--
-- 사용자 관리
--
CREATE TABLE `users` (
    `id` BIGINT(20) NOT NULL AUTO_INCREMENT,
    `username` VARCHAR(50) NOT NULL,
    `password` VARCHAR(150) NOT NULL,
    `name` VARCHAR(255) NOT NULL,
    `email` VARCHAR(255) NOT NULL,
    `lang` VARCHAR(255) NOT NULL,
    `state` VARCHAR(255) NOT NULL,
    `created_on` DATETIME NOT NULL,
    `last_modified_on` DATETIME NULL DEFAULT NULL,
    PRIMARY KEY (`id`),
    UNIQUE INDEX `UK_USERS_USERNAME` (`username`),
    UNIQUE INDEX `UK_USERS_EMAIL` (`email`)
)
COLLATE='utf8_general_ci'
ENGINE=InnoDB;

--
-- 사용자 ROLE 관리
-- 
CREATE TABLE `user_roles` (
    `id` INT(11) NOT NULL AUTO_INCREMENT,
    `name` VARCHAR(50) NOT NULL,
    `user_id` BIGINT(20) NULL DEFAULT NULL,
    PRIMARY KEY (`id`),
    UNIQUE INDEX `UK_USERROLES_NAME_USERID` (`name`, `user_id`),
    INDEX `FK_USERROLES_USERID_USERS_ID` (`user_id`),
    CONSTRAINT `FK_USERROLES_USERID_USERS_ID` FOREIGN KEY (`user_id`) REFERENCES `users` (`id`)
)
COLLATE='utf8_general_ci'
ENGINE=InnoDB;
```