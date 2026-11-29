## 3. Database Schema
```yaml
version: "3"
tables:
  users:
    columns:
      id:
        type: UUID
        pk: true
        default: gen_random_uuid()
      email:
        type: VARCHAR(255)
        unique: true
        nullable: false
      hashed_password:
        type: VARCHAR(255)
        nullable: false
      created_at:
        type: TIMESTAMPTZ
        default: CURRENT_TIMESTAMP
    indexes:
      - name: idx_users_email
        columns: [email]

  tasks:
    columns:
      id:
        type: UUID
        pk: true
        default: gen_random_uuid()
      user_id:
        type: UUID
        fk: users.id
        nullable: false
        on_delete: CASCADE
      title:
        type: VARCHAR(255)
        nullable: false
      completed:
        type: BOOLEAN
        default: false
        nullable: false
      created_at:
        type: TIMESTAMPTZ
        default: CURRENT_TIMESTAMP
      updated_at:
        type: TIMESTAMPTZ
        default: CURRENT_TIMESTAMP
    indexes:
      - name: idx_tasks_user_id_created_at
        columns: [user_id, created_at]
```