```mermaid
erDiagram
    %% ==========================================
    %% 1. マスターデータ (Users / Cards)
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
    %% 2. ゲーム進行管理 (Games / GamePlayers / Turns)
    %% ==========================================
    Games ||--|{ GamePlayers : "has 2 players"
    Games ||--o{ GameCards : "manages all cards"
    Games ||--o{ Turns : "consists of"

    Games {
        bigint id PK
        integer status "0:Matching, 1:Playing, 2:Finished"
        integer seed "乱数シード"
        bigint winner_id FK "Users.id (nullable)"
        bigint loser_id FK "Users.id (nullable)"
        string finish_reason
        datetime finished_at
        datetime created_at
        datetime updated_at
    }

    GamePlayers {
        bigint id PK
        bigint game_id FK "Games.id"
        bigint user_id FK "Users.id"
        integer role "0:Host, 1:Guest"
        integer hp "現在HP"
        integer san "現在SAN値"
        datetime created_at
        datetime updated_at
        %% ※ JSONデータ(hand/deck/graveyard)は廃止
    }

    Turns {
        bigint id PK
        bigint game_id FK "Games.id (★必須)"
        integer turn_number "1, 2, 3..."
        integer status "0:Planning, 1:Resolving, 2:Done"
        datetime created_at
        datetime updated_at
    }

    %% ==========================================
    %% 3. カード実体管理 (GameCards / Modifiers)
    %% ==========================================
    GameCards ||--o{ GameCardModifiers : "has effects"
    GameCards ||--o{ Moves : "acts / is targeted"

    GameCards {
        bigint id PK
        bigint game_id FK "Games.id"
        bigint user_id FK "Users.id"
        bigint card_id FK "Cards.id"
        
        %% 場所と順序
        integer location "0:Deck, 1:Hand, 2:Board, 3:Graveyard"
        integer position_in_stack "山・手札での並び順"
        integer position "盤面位置 (0:Left, 1:Center, 2:Right)"
        
        %% パラメータ
        integer current_hp "現在HP"
        integer current_attack "現在攻撃力"
        integer summoned_turn "召喚酔い判定用"
        
        datetime created_at
        datetime updated_at
    }

    GameCardModifiers {
        bigint id PK
        bigint game_card_id FK "GameCards.id"
        
        integer modification_type "0:Buff, 1:Debuff, 2:Status"
        integer effect_type "0:Atk, 1:Hp, 2:Stun..."
        integer value "変動値"
        integer duration "残りターン数 (null:永続)"
        string source_name "ログ用"
        
        datetime created_at
        datetime updated_at
    }

    %% ==========================================
    %% 4. 行動とログ (Moves / BattleLogs)
    %% ==========================================
    Turns ||--|{ Moves : "tracks"
    Turns ||--o{ BattleLogs : "logs"

    Moves {
        bigint id PK
        bigint turn_id FK "Turns.id"
        bigint user_id FK "Users.id"
        
        %% 行動主体（カード個体）
        bigint game_card_id FK "GameCards.id"
        
        integer action_type "0:Play, 1:Attack..."
        
        %% 行動対象（カード個体 or プレイヤー）
        bigint target_game_card_id FK "GameCards.id (nullable)"
        integer target_player_id "GamePlayers.id (nullable)"

        datetime created_at
        datetime updated_at
    }

    BattleLogs {
        bigint id PK
        bigint turn_id FK "Turns.id"
        json logs "表示用構造化JSON"
        datetime created_at
        datetime updated_at
    }
```