```mermaid
erDiagram
    USER ||--o{ STUDENT : "is"
    USER ||--o{ STAFF : "is"
    USER {
        string id PK "UUIDv7 プライマリキー"
        string email "ユニークなメールアドレス"
        string password_digest "ハッシュ化されたパスワード"
        string userable_type "ロール（Student, Staff）"
        string userable_id "ポリモーフィック関連のID, UUIDv7"
    }
    STUDENT {
        string id PK "UUIDv7 プライマリキー"
        string user_id FK "usersテーブルの外部キー, UUIDv7"
        string name "学生の名前"
        string student_number "学籍番号"
        string class_id "クラス記号"
        string selected_class_id "クラス記号"
        string staff_id "担任Staffのid"
        boolean has_manager_role "マネージャーロールがあるかどうか"
    }
    STAFF {
        string id PK "UUIDv7 プライマリキー"
        string user_id FK "usersテーブルの外部キー, UUIDv7"
        string name "スタッフの名前"
    }
    SUBJECT ||--o{ SUBMISSION : contains
    STAFF ||--o{ SUBJECT : creates
    STUDENT ||--o{ SUBMISSION : submits
    SUBJECT {
        string id PK "UUIDv7 プライマリキー"
        int number "課題No."
        string title "課題主題"
        string code "科目記号"
        string description "課題の説明"
        string created_by FK "課題を作成したスタッフのID, UUIDv7"
        datetime deadline "課題の締め切り日時"
    }
    SUBMISSION {
        string id PK "UUIDv7 プライマリキー"
        string subject_id FK "subjectsテーブルの外部キー, UUIDv7"
        string student_id FK "studentsテーブルの外部キー, UUIDv7"
        datetime submitted_at "提出日時"
        string content "提出内容"
    }

```
