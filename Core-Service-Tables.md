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

continents_tb
	CREATE TABLE `continents_tb` (
  `continent_code` varchar(5) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL,
  `continent_name` varchar(50) NOT NULL,
  `continent_name_en` varchar(50) NOT NULL,
  `continent_name_es` varchar(50) NOT NULL,
  `continent_name_fr` varchar(50) NOT NULL,
  `continent_name_id` varchar(50) NOT NULL,
  `number_of_countries` int(11) DEFAULT 0,
  `area_sq_km` decimal(15,2) DEFAULT NULL,
  `population` bigint(20) DEFAULT NULL,
  `description` text DEFAULT NULL,
  PRIMARY KEY (`continent_code`)
) ENGINE=InnoDB DEFAULT CHARSET=latin1 COLLATE=latin1_swedish_ci

languages_tb
	CREATE TABLE `languages_tb` (
  `language_id` varchar(10) NOT NULL,
  `language_name_en` varchar(255) NOT NULL,
  `language_name_id` varchar(255) DEFAULT NULL,
  `language_name_fr` varchar(255) DEFAULT NULL,
  `language_name_es` varchar(255) DEFAULT NULL,
  `languages_native_name` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `lang_region` varchar(10) DEFAULT NULL,
  `language_code` varchar(10) NOT NULL,
  `country_code` varchar(2) DEFAULT NULL,
  `language_active` tinyint(1) DEFAULT 1,
  `text_direction` enum('LTR','RTL') DEFAULT 'LTR',
  `plural_forms` varchar(255) DEFAULT NULL,
  `date_format` varchar(20) DEFAULT NULL,
  `time_format` varchar(20) DEFAULT NULL,
  `currency_code` varchar(10) DEFAULT NULL,
  `created_at` timestamp NOT NULL DEFAULT current_timestamp(),
  `updated_at` timestamp NOT NULL DEFAULT current_timestamp() ON UPDATE current_timestamp(),
  `locale` varchar(10) DEFAULT NULL,
  `fallback_lang_id` varchar(10) DEFAULT NULL,
  PRIMARY KEY (`language_id`),
  KEY `fallback_lang_id` (`fallback_lang_id`)
) ENGINE=MyISAM DEFAULT CHARSET=latin1 COLLATE=latin1_swedish_ci


watersheds_tb
	CREATE TABLE `watersheds_tb` (
  `watershed_id` int(11) NOT NULL AUTO_INCREMENT,
  `watershed_name` varchar(255) NOT NULL,
  `watershed_name_en` varchar(255) NOT NULL,
  `watershed_name_fr` varchar(255) NOT NULL,
  `watershed_name_es` varchar(255) NOT NULL,
  `watershed_name_id` varchar(255) NOT NULL,
  `continent_code` varchar(5) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL,
  `area_sq_km` decimal(15,2) DEFAULT NULL,
  `main_rivers` text DEFAULT NULL,
  `population` int(11) DEFAULT NULL,
  `description` text DEFAULT NULL,
  `average_rainfall_mm` decimal(8,2) DEFAULT NULL,
  `basin_type` enum('closed basin','river basin','lake basin','glacier basin','sea basin','ocean basin') DEFAULT 'river basin',
  `elevation_range_m` varchar(50) DEFAULT NULL,
  `biodiversity_index` decimal(5,2) DEFAULT NULL,
  `species_richness` int(11) DEFAULT NULL,
  `species_evenness` decimal(5,2) DEFAULT NULL,
  `simpsons_index` decimal(5,2) DEFAULT NULL,
  `shannon_wiener_index` decimal(5,2) DEFAULT NULL,
  PRIMARY KEY (`watershed_id`),
  KEY `continent_code` (`continent_code`),
  CONSTRAINT `watersheds_tb_ibfk_1` FOREIGN KEY (`continent_code`) REFERENCES `continents_tb` (`continent_code`)
) ENGINE=InnoDB AUTO_INCREMENT=246 DEFAULT CHARSET=latin1 COLLATE=latin1_swedish_ci