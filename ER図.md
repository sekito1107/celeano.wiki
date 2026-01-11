```mermaid
erDiagram
    Users ||--o{ GamePlayers : "participates in"
    Users ||--o{ Games : "wins/loses"
    Users ||--o{ Moves : "performs"
    
    %% ゲーム管理
    Games ||--|{ GamePlayers : "has 2"
    Games ||--o{ Turns : "consists of"
    Games ||--o{ GameCards : "manages all cards"

    %% カード実体と修飾子
    Cards ||--o{ GameCards : "instantiated as"
    Users ||--o{ GameCards : "owns"
    GameCards ||--o{ GameCardModifiers : "has active effects"

    %% 行動とログ
    Turns ||--|{ Moves : "tracks actions"
    Turns ||--o{ BattleLogs : "generates logs"
    
    %% Moveは「具体的なカード個体」を指す
    GameCards ||--o{ Moves : "is actor of"
    GameCards ||--o{ Moves : "is target of"

    %% ==========================================
    %% 1. マスターデータ
    %% ==========================================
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
        integer cost "コスト基礎値"
        integer attack "攻撃力基礎値"
        integer hp "体力基礎値"
        string keyword "検索用タグ (guardian, haste)"
        text description
        string image_name
    }

    %% ==========================================
    %% 2. ゲーム進行・プレイヤー
    %% ==========================================
    Games {
        bigint id PK
        integer status "0:Matching, 1:Playing, 2:Finished"
        integer seed "乱数シード"
        bigint winner_id FK
        bigint loser_id FK
        string finish_reason
        datetime finished_at
    }

    GamePlayers {
        bigint id PK
        bigint game_id FK
        bigint user_id FK
        integer role "0:Host, 1:Guest"
        integer hp "プレイヤーHP"
        integer san "プレイヤーSAN値"
        %% JSONデータ(hand, deck)は全廃
    }

    %% ==========================================
    %% 3. カードインスタンス (最重要テーブル)
    %% ==========================================
    GameCards {
        bigint id PK
        bigint game_id FK
        bigint user_id FK "所有者"
        bigint card_id FK "マスターデータ参照"
        
        %% ★場所管理: デッキ・手札・場・墓地 全てここで管理
        integer location "0:Deck, 1:Hand, 2:Board, 3:Graveyard, 4:Banished"
        
        %% ★順序管理: デッキや手札での並び順
        integer position_in_stack "0, 1, 2..."
        
        %% ★盤面位置: Boardにある時のみ使用
        integer position "0:Left, 1:Center, 2:Right"
        
        %% 状態
        integer current_hp "ダメージ計算後の現在HP"
        integer current_attack "バフ込みの現在攻撃力(キャッシュ)"
        integer summoned_turn "召喚酔い判定用"
        boolean is_acted "このターン行動済みか"
    }

    %% ==========================================
    %% 4. バフ・デバフ (正規化)
    %% ==========================================
    GameCardModifiers {
        bigint id PK
        bigint game_card_id FK
        
        %% 効果の種類
        integer modification_type "0:Buff, 1:Debuff, 2:StatusEffect"
        integer effect_type "0:AttackMod, 1:HpMod, 2:Stun, 3:Silence, 4:Shield"
        
        %% 数値と期間
        integer value "変動値 (+100, -200など)"
        integer duration "残りターン数 (null=永続)"
        
        %% ログ用メタデータ
        string source_name "何による効果か (火の玉, 雄叫び)"
    }

    %% ==========================================
    %% 5. ターン・ログ
    %% ==========================================
    Turns {
        bigint id PK
        bigint game_id FK
        integer turn_number
        integer status "0:Planning, 1:Resolving, 2:Done"
    }

    Moves {
        bigint id PK
        bigint turn_id FK
        bigint user_id FK
        
        %% どの「個体」が動いたか
        bigint game_card_id FK 
        
        %% 何をしたか
        integer action_type "0:Play, 1:Attack, 2:Ability..."
        
        %% 対象（攻撃先など）
        bigint target_game_card_id FK "nullable"
        integer target_player_id FK "nullable (プレイヤーへの攻撃時)"
    }

    BattleLogs {
        bigint id PK
        bigint turn_id FK
        json logs "構造化JSON (表示専用)"
    }
```