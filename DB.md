```mermaid
erDiagram
    USER ||--o{ STUDENT : "is"
    USER ||--o{ STAFF : "is"
    USER {
        string id PK NN "UUIDv7 プライマリキー"
        string email NN "ユニークなメールアドレス"
        string password_digest NN "ハッシュ化されたパスワード"
        string userable_type NN "ロール（Student, Staff）"
        string userable_id NN "ポリモーフィック関連のID, UUIDv7"
    }
    STUDENT {
        string id PK NN "UUIDv7 プライマリキー"
        string user_id FK NN "usersテーブルの外部キー, UUIDv7"
        string staff_id FK NN "担任Staffのid, UUIDv7"
        string name NN "学生の名前"
        string student_number NN "学籍番号"
        string class_id NN "クラス記号"
        string selected_class_id NN "選択したクラス記号"
        boolean has_manager_role NN "マネージャーロールがあるかどうか"
    }
    STAFF {
        string id PK NN "UUIDv7 プライマリキー"
        string user_id FK NN "usersテーブルの外部キー, UUIDv7"
        string name NN "スタッフの名前"
    }
    SUBJECT ||--o{ SUBMISSION : contains
    STAFF ||--o{ SUBJECT : creates
    STUDENT ||--o{ SUBMISSION : submits
    SUBJECT {
        string id PK NN "UUIDv7 プライマリキー"
        int number NN "課題No."
        string title NN "課題主題"
        string code NN "科目記号"
        string description NN "課題の説明"
        string created_by FK NN "課題を作成したスタッフのID, UUIDv7"
        datetime deadline NN "課題の締め切り日時"
    }
    SUBMISSION {
        string id PK NN "UUIDv7 プライマリキー"
        string subject_id FK NN "subjectsテーブルの外部キー, UUIDv7"
        string student_id FK NN "studentsテーブルの外部キー, UUIDv7"
        datetime submitted_at NN "提出日時"
        string content NN "提出内容"
    }

```
