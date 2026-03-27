CREATE TABLE `communities_tb` (
  `community_id` int(11) NOT NULL AUTO_INCREMENT,
  `com_name` varchar(255) NOT NULL,
  `com_country` varchar(100) NOT NULL,
  `com_type` varchar(100) NOT NULL,
  `com_location_full` text DEFAULT NULL,
  `com_lang` varchar(50) NOT NULL,
  `com_status` varchar(50) DEFAULT 'active',
  `created_at` timestamp NOT NULL DEFAULT current_timestamp(),
  `updated_at` timestamp NOT NULL DEFAULT current_timestamp() ON UPDATE current_timestamp(),
  `country_id` int(11) DEFAULT NULL,
  PRIMARY KEY (`community_id`),
  UNIQUE KEY `com_name` (`com_name`) USING HASH,
  KEY `fk_country_id` (`country_id`)
) ENGINE=MyISAM AUTO_INCREMENT=3109 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci