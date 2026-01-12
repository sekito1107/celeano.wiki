```mermaid
erDiagram
    %% ==========================================
    %% 1. マスターデータ
    %% ==========================================
    Users ||--o{ GamePlayers : "participates"
    Users ||--o{ Games : "wins/loses"
    Users ||--o{ GameCards : "owns"
    Users ||--o{ Moves : "performs"

    Cards ||--o{ GameCards : "instantiated as"

    Users {
        bigint id PK
        string name
        string email
        string password_digest
        datetime created_at
        datetime updated_at
    }

    Cards {
        bigint id PK
        string name
        %% ★追加: Rubyのロジックと紐付けるための識別子
        string key_code "UNQ, Not Null (例: deep_ones)"
        
        integer card_type "0:Unit, 1:Spell"
        integer cost
        integer attack
        integer hp
        string keyword
        text description
        string image_name
        datetime created_at
        datetime updated_at
    }

    %% ==========================================
    %% 2. ゲーム進行管理
    %% ==========================================
    Games ||--|{ GamePlayers : "has 2 players"
    Games ||--o{ GameCards : "manages all cards"
    Games ||--o{ Turns : "consists of"

    Games {
        bigint id PK
        integer status
        integer seed
        bigint winner_id FK "nullable"
        bigint loser_id FK "nullable"
        string finish_reason
        datetime finished_at
        datetime created_at
        datetime updated_at
    }

    GamePlayers {
        bigint id PK
        bigint game_id FK
        bigint user_id FK
        integer role "0:Host, 1:Guest"
        integer hp
        integer san
        datetime created_at
        datetime updated_at
        %% JSONデータは全廃
    }

    Turns {
        bigint id PK
        bigint game_id FK "★必須"
        integer turn_number
        integer status
        datetime created_at
        datetime updated_at
    }

    %% ==========================================
    %% 3. カード実体管理
    %% ==========================================
    GameCards ||--o{ GameCardModifiers : "has effects"
    GameCards ||--o{ Moves : "acts / is targeted"

    GameCards {
        bigint id PK
        bigint game_id FK
        bigint user_id FK
        bigint card_id FK
        
        %% 場所・順序
        integer location "0:Deck, 1:Hand, 2:Board, 3:Graveyard"
        integer position_in_stack
        integer position "盤面位置"
        
        %% パラメータ
        integer current_hp
        integer current_attack
        integer summoned_turn
        
        datetime created_at
        datetime updated_at
    }

    GameCardModifiers {
        bigint id PK
        bigint game_card_id FK
        integer modification_type
        integer effect_type
        integer value
        integer duration
        string source_name
        datetime created_at
        datetime updated_at
    }

    %% ==========================================
    %% 4. 行動とログ
    %% ==========================================
    Turns ||--|{ Moves : "tracks"
    Turns ||--o{ BattleLogs : "logs"

    Moves {
        bigint id PK
        bigint turn_id FK
        bigint user_id FK
        bigint game_card_id FK
        integer action_type
        bigint target_game_card_id FK "nullable"
        integer target_player_id "nullable"
        datetime created_at
        datetime updated_at
    }

    BattleLogs {
        bigint id PK
        bigint turn_id FK
        json logs
        datetime created_at
        datetime updated_at
    }
```