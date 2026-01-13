```mermaid
erDiagram
    users ||--o{ games : "wins/loses"
    users ||--o{ game_players : "plays as"
    users ||--o{ game_cards : "owns"
    users ||--o{ moves : "makes"
    
    games ||--o{ game_players : "has"
    games ||--o{ game_cards : "contains"
    games ||--o{ turns : "has"
    
    game_players ||--o{ game_cards : "holds"
    game_players ||--o{ moves : "targeted by"
    
    cards ||--o{ game_cards : "instance of"
    cards ||--o{ card_keywords : "has"
    
    keywords ||--o{ card_keywords : "belongs to"
    
    turns ||--o{ battle_logs : "records"
    turns ||--o{ moves : "contains"
    
    game_cards ||--o{ game_card_modifiers : "modified by"
    game_cards ||--o{ moves : "performs/targets"
    
    users {
        integer id PK
        string name
        datetime created_at
        datetime updated_at
    }
    
    games {
        integer id PK
        integer winner_id FK
        integer loser_id FK
        integer seed
        integer status
        string finish_reason
        datetime finished_at
        datetime created_at
        datetime updated_at
    }
    
    game_players {
        integer id PK
        integer game_id FK
        integer user_id FK
        integer role
        integer hp
        integer san
        boolean ready
        datetime created_at
        datetime updated_at
    }
    
    cards {
        integer id PK
        string key_code
        string name
        integer card_type
        string cost
        string attack
        integer hp
        integer threshold_san
        text description
        string image_name
        datetime created_at
        datetime updated_at
    }
    
    game_cards {
        integer id PK
        integer game_id FK
        integer user_id FK
        integer game_player_id FK
        integer card_id FK
        string current_attack
        integer current_hp
        integer location
        integer position
        integer position_in_stack
        integer summoned_turn
        datetime created_at
        datetime updated_at
    }
    game_card_modifiers {
        integer id PK
        integer game_card_id FK
        integer effect_type
        integer modification_type
        integer value
        integer duration
        string source_name
        datetime created_at
        datetime updated_at
    }
    
    moves {
        integer id PK
        integer user_id FK
        integer turn_id FK
        integer game_card_id FK
        integer target_game_card_id FK
        integer target_player_id FK
        integer action_type
        integer position
        datetime created_at
        datetime updated_at
    }
    turns {
        integer id PK
        integer game_id FK
        integer turn_number
        integer status
        datetime created_at
        datetime updated_at
    }
    battle_logs {
        integer id PK
        integer turn_id FK
        string event_type
        json details
        datetime created_at
        datetime updated_at
    }
    keywords {
        integer id PK
        string name
        text description
        datetime created_at
        datetime updated_at
    }
    card_keywords {
        integer id PK
        integer card_id FK
        integer keyword_id FK
        datetime created_at
        datetime updated_at
    }
```