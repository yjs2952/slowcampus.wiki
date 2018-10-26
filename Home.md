DB 테이블 구조

-- 유저
CREATE TABLE `user` (
    `id` varchar(20) NOT NULL,
    `password` varchar(20) NOT NULL,
    `nickname` varchar(20) NOT NULL,
    `email` varchar(50) NOT NULL,
    `photo` varchar(255),
    `regdate` timestamp DEFAULT CURRENT_TIMESTAMP,
    `upddate` timestamp DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (`id`)
);

CREATE TABLE `user_authority` (
    `user_id` varchar(20) NOT NULL,
    `authority_id` bigint(20) NOT NULL
);

CREATE TABLE `authority` (
    `authority_id` bigint(20) NOT NULL auto_increment,
    `authority_name` varchar(20) NOT NULL,
    PRIMARY KEY (`authority_id`)
);

CREATE TABLE `board` (
    `id` bigint(20) NOT NULL auto_increment,
    `title` varchar(50) NOT NULL,
    `read_count` int(10) NOT NULL,
    `user_id` varchar(20) NOT NULL,
    `category` int(1) NOT NULL,
    `parent_board_id` bigint(20),
    `depth` int(10),
    `regdate` timestamp DEFAULT CURRENT_TIMESTAMP,
    `upddate` timestamp DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (`id`)
);

CREATE TABLE `board_content` (
    `board_id` bigint(20) NOT NULL,
    `board_content` varchar(2000) NOT NULL
);

CREATE TABLE `file` (
    `id` bigint(20) NOT NULL auto_increment,
    `original_name` varchar(255) NOT NULL,
    `save_name` varchar(255) NOT NULL,
    `path` varchar(255) NOT NULL,
    `size` int(11) NOT NULL,
    `type` varchar(50) NOT NULL,
    `board_id` bigint(20) NOT NULL,
    `regdate` timestamp DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (`id`)
);

CREATE TABLE `reply` (
    `id` bigint(20) NOT NULL auto_increment,
    `board_id` bigint(20) NOT NULL,
    `content` varchar(200) NOT NULL,
    `user_nicjname` varchar(20) NOT NULL,
    `parent_nickname` bigint(20),
    `regdate` timestamp DEFAULT CURRENT_TIMESTAMP,
    `upddate` timestamp DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (`id`)
);

ALTER TABLE `user_authority` ADD FOREIGN KEY (`user_id`) REFERENCES `user`(`id`);
ALTER TABLE `user_authority` ADD FOREIGN KEY (`authority_id`) REFERENCES `authority`(`authority_id`);
ALTER TABLE `board` ADD FOREIGN KEY (`user_id`) REFERENCES `user`(`id`);
ALTER TABLE `board_content` ADD FOREIGN KEY (`board_id`) REFERENCES `board`(`id`);