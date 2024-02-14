```mermaid
erDiagram
    USER ||--o{ STUDENT : "is"
    USER ||--o{ STAFF : "is"
    USER {
        int id PK "プライマリキー"
        string email "ユニークなメールアドレス"
        string password_digest "ハッシュ化されたパスワード"
        string userable_type "ロール（Student, Staff）"
        int userable_id "ポリモーフィック関連のID"
    }
    STUDENT {
        int id PK "プライマリキー"
        int user_id FK "usersテーブルの外部キー"
        string name "学生の名前"
        string student_number "学籍番号"
        string class_id "クラス記号"
        boolean has_manager_role "マネージャーロールがあるかどうか"
    }
    STAFF {
        int id PK "プライマリキー"
        int user_id FK "usersテーブルの外部キー"
        string name "スタッフの名前"
        string department "部署"
    }
    SUBJECT ||--o{ SUBMISSION : contains
    STAFF ||--o{ SUBJECT : creates
    STUDENT ||--o{ SUBMISSION : submits
    SUBJECT {
        int id PK "プライマリキー"
        int assignment_number "課題No."
        string title "課題主題"
        string code　"科目記号"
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
