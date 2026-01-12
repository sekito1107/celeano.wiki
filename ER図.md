```mermaid
erDiagram
    %% ==========================
    %% 1. マスターデータ
    %% ==========================
    Users ||--o{ GamePlayers : "participates"
    Users ||--o{ Games : "wins/loses"
    
    Cards ||--o{ GameCards : "instantiated as"

    Users {
        bigint id PK
        string name
        string email
    }

    Cards {
        bigint id PK
        string name
        integer card_type "0:Unit, 1:Spell"
        integer cost
        integer attack
        integer hp
        string keyword
        text description
    }

    %% ==========================
    %% 2. ゲーム状態 (正規化済み)
    %% ==========================
    Games ||--|{ GamePlayers : "has"
    Games ||--o{ Turns : "consists of"
    Games ||--o{ GameCards : "manages all cards"

    Games {
        bigint id PK
        integer status
        integer seed
        bigint winner_id FK
        bigint loser_id FK
    }

    GamePlayers {
        bigint id PK
        bigint game_id FK
        bigint user_id FK
        integer role "0:Host, 1:Guest"
        integer hp
        integer san
        %% JSONデータは全廃
    }

    %% ==========================
    %% 3. カード実体 (最重要)
    %% ==========================
    GameCards ||--o{ GameCardModifiers : "has effects"
    
    GameCards {
        bigint id PK
        bigint game_id FK
        bigint user_id FK
        bigint card_id FK
        
        %% 場所: Deck(0), Hand(1), Board(2), Graveyard(3)
        integer location 
        
        %% 順序: 山札・手札での並び順 (0, 1, 2...)
        integer position_in_stack 
        
        %% 配置: 盤面での位置 (0:Left, 1:Center, 2:Right)
        integer position 
        
        %% パラメータ
        integer current_hp
        integer current_attack
        integer summoned_turn "召喚酔い判定用"
    }

    GameCardModifiers {
        bigint id PK
        bigint game_card_id FK
        integer modification_type "0:Buff, 1:Debuff, 2:Status"
        integer effect_type "0:Atk, 1:Hp, 2:Stun..."
        integer value "+100, -200"
        integer duration "残りターン"
    }

    %% ==========================
    %% 4. 行動とログ
    %% ==========================
    Turns ||--|{ Moves : "tracks"
    Turns ||--o{ BattleLogs : "logs"

    GameCards ||--o{ Moves : "is actor/target"

    Turns {
        bigint id PK
        integer turn_number
        integer status
    }

    Moves {
        bigint id PK
        bigint turn_id FK
        bigint user_id FK
        bigint game_card_id FK "行動したカード"
        integer action_type
        bigint target_game_card_id "対象カード(任意)"
    }

    BattleLogs {
        bigint id PK
        bigint turn_id FK
        json logs "表示用JSON (検索不可)"
    }
```