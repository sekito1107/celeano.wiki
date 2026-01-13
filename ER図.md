```mermaid
erDiagram
    users {
        int id PK
        string name
    }
    games {
        int id PK
        int seed
        int status "matching/playing/finished"
        int winner_id FK
        int loser_id FK
        string finish_reason
        datetime finished_at
    }
    game_players {
        int id PK
        int game_id FK
        int user_id FK
        int hp "default: 20"
        int san "default: 20"
        int role "host/guest"
        boolean ready "NEW: 準備完了フラグ"
    }
    keywords {
        int id PK
        string name UK "haste, guardian等"
        text description
    }
    cards {
        int id PK
        string key_code UK
        string name
        int card_type "unit/spell"
        string cost "例: 2, 1d6"
        string attack "例: 3, 2d6+1"
        int hp
        int threshold_san "狂気発動閾値"
        text description
    }
    card_keywords {
        int id PK
        int card_id FK
        int keyword_id FK
    }
    game_cards {
        int id PK
        int game_id FK
        int game_player_id FK
        int user_id FK
        int card_id FK
        int location "deck/hand/board/graveyard"
        int position "left/center/right"
        int position_in_stack
        int current_hp
        int current_attack
        int summoned_turn
    }
    game_card_modifiers {
        int id PK
        int game_card_id FK
        int modifier_type "poison/stun/attack_buff/hp_buff"
        int value
        int duration "残りターン数"
        string source_name "付与元のカード名"
    }
    turns {
        int id PK
        int game_id FK
        int turn_number
        int status "planning/resolving/done"
    }
    moves {
        int id PK
        int turn_id FK
        int user_id FK
        int game_card_id FK
        int action_type "play/attack/spell"
        int position
        int target_game_card_id FK
        int target_player_id FK
    }
    battle_logs {
        int id PK
        int turn_id FK
        string event_type
        json details
    }
    users ||--o{ game_players : "participates"
    games ||--o{ game_players : "has"
    games ||--o{ game_cards : "has"
    games ||--o{ turns : "has"
    game_players ||--o{ game_cards : "owns"
    cards ||--o{ game_cards : "template"
    cards ||--o{ card_keywords : "has"
    keywords ||--o{ card_keywords : "used_by"
    game_cards ||--o{ game_card_modifiers : "affected_by"
    turns ||--o{ moves : "has"
    turns ||--o{ battle_logs : "has"
    moves }o--|| game_cards : "uses"
    moves }o--o| game_cards : "targets"
    moves }o--o| game_players : "targets_player"
```