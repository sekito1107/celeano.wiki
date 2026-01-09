```mermaid
erDiagram
    Users ||--o{ GamePlayers : "plays as"
    Users ||--o{ Games : "wins/loses"
    
    Games ||--|{ GamePlayers : "has 2"
    Games ||--o{ Turns : "consists of"
    Games ||--o{ GameCards : "contains board state"

    Turns ||--|{ Moves : "has player actions"
    Turns ||--o{ BattleLogs : "generates logs"

    GamePlayers ||--o{ Moves : "makes"
    
    Cards ||--o{ GameCards : "instantiated as"
    Cards ||--o{ Moves : "references"

    %% マスターデータ
    Users {
        bigint id PK
        string name "ユーザー名"
        datetime created_at
        datetime updated_at
    }

    Cards {
        bigint id PK
        string name "カード名"
        integer card_type "0:Unit, 1:Spell"
        string cost "コスト(SAN)。ダイス可 '1d6'"
        string attack "攻撃力。ダイス可 '1d6+1'"
        integer hp "体力(固定値)"
        string keyword "検索用タグ 'guardian,haste'"
        integer sanity_threshold "狂気発動の閾値"
        string madness_param "狂気時の代替値"
        text madness_text "狂気時の説明文"
        text description "通常時の効果説明"
        text flavor_text "世界観テキスト"
        string image_name
    }

    %% ゲーム進行・状態
    Games {
        bigint id PK
        integer status "0:Matching, 1:Playing, 2:Finished"
        integer turn_count "現在のターン数"
        string finish_reason "HP0 / SAN0 / DeckOut"
        datetime finished_at
        bigint winner_id FK "Users.id"
        bigint loser_id FK "Users.id"
        integer seed "★リプレイ用乱数シード"
    }

    GamePlayers {
        bigint id PK
        bigint game_id FK
        bigint user_id FK
        integer role "0:Host, 1:Guest"
        integer hp "現在HP"
        integer san "現在SAN"
        json deck_data "★山札のカードID配列"
        json hand_data "★手札のカードID配列"
        json graveyard_data "★墓地のカードID配列"
    }

    GameCards {
        bigint id PK
        bigint game_id FK
        bigint user_id FK "所有者"
        bigint card_id FK "Cards.id"
        integer position "0:Left, 1:Center, 2:Right"
        integer current_hp "現在HP"
        integer summoned_turn "★召喚されたターン(召喚酔い判定)"
        json status_effects "★毒・スタン・守護など {'poison':1, 'guardian':true}"
    }

    %% ターン進行・ログ
    Turns {
        bigint id PK
        bigint game_id FK
        integer turn_number "ラウンド数(1, 2...)"
        integer status "0:Planning, 1:Resolving, 2:Done"
    }

    Moves {
        bigint id PK
        bigint turn_id FK
        bigint user_id FK
        bigint card_id FK "Cards.id"
        integer position "配置位置(Spellなら対象など)"
    }

    BattleLogs {
        bigint id PK
        bigint turn_id FK
        text message "クライアント表示用ログ"
    }
```