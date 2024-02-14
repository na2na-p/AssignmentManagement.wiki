```mermaid
erDiagram
    USER ||--o{ STUDENT : "is"
    USER ||--o{ STAFF : "is"
    USER ||--o{ MANAGER : "is"
    USER {
        int id PK "プライマリキー"
        string email "ユニークなメールアドレス"
        string password_digest "ハッシュ化されたパスワード"
        string userable_type "ロール（Student, Staff, Manager）"
        int userable_id "ポリモーフィック関連のID"
    }
    STUDENT {
        int id PK "プライマリキー"
        int user_id FK "usersテーブルの外部キー"
        string name "学生の名前"
        string grade "学年"
    }
    STAFF {
        int id PK "プライマリキー"
        int user_id FK "usersテーブルの外部キー"
        string name "スタッフの名前"
        string department "部署"
    }
    MANAGER {
        int id PK "プライマリキー"
        int user_id FK "usersテーブルの外部キー"
        string name "マネージャーの名前"
        string department "管理部署"
    }
    SUBJECT ||--o{ SUBMISSION : contains
    STAFF ||--o{ SUBJECT : creates
    STUDENT ||--o{ SUBMISSION : submits
    SUBJECT {
        int id PK "プライマリキー"
        string title "課題のタイトル"
        string description "課題の説明"
        int created_by FK "課題を作成したスタッフのID"
        datetime deadline "課題の締め切り日時"
    }
    SUBMISSION {
        int id PK "プライマリキー"
        int subject_id FK "subjectsテーブルの外部キー"
        int student_id FK "studentsテーブルの外部キー"
        datetime submitted_at "提出日時"
        string content "提出内容"
    }
```
