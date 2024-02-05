``` Scala
create table dsAlineacionesXToreno(
id   VARCHAR(255)  DEFAULT NULL,
squads_player_id    text,
squads_tournament_id text,    
squads_team_id    text,
squads_shirt_number     VARCHAR(255),
squads_position_name    text,
players_family_name     text,
players_given_name    text,
players_birth_date     text,
players_female    VARCHAR(255),
players_goal_keeper    VARCHAR(255),
players_defender    VARCHAR(255),
players_midfielder    VARCHAR(255),
players_forward VARCHAR(255)
 ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```