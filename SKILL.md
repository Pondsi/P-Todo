# P-Todo REST API Skill

---



## English

> Use this skill when users need to interact with the P-Todo todo application.
> Triggers: 待办, 任务, P-Todo, todo, task, タスク, 作業, tâche, 할일, Aufgabe, tarea, tarefa

**Prerequisites:** P-Todo app must be running (port 9527). Verify with `http://localhost:9527/api/health`.

**Port:** 9527 (configurable in Settings, requires restart)
**Database:** SQLite, located at `~/P-Todo/data/P-Todo.db`
**Logs:** `~/P-Todo/data/P-Todo.log`
**Supported languages:** zh, zh-TW, en, ja, ko, fr, de, es, pt

### Health Check
```
GET /api/health
```

### Todo Management
```
GET    /api/todos              List all todos
GET    /api/todos/{id}         Get single todo
POST   /api/todos              Create todo (body: {title, description, priority, assigneeId, dueDate, tags})
PUT    /api/todos/{id}         Update todo
DELETE /api/todos/{id}         Delete todo
POST   /api/todos/{id}/complete Toggle completion
POST   /api/todos/{id}/claim   Claim todo (body: {userId}, assigns and sets in progress)
```

### Comments
```
GET    /api/todos/{id}/comments  Get comments
POST   /api/todos/{id}/comments  Add comment (body: {userId, content})
DELETE /api/comments/{id}        Delete comment
```

### User Management
```
GET    /api/users              List users
POST   /api/users              Create user (body: {name})
PUT    /api/users/{id}         Update user
DELETE /api/users/{id}         Delete user
```

### Statistics & Search
```
GET    /api/stats              Get statistics
GET    /api/search?q=keyword   Search todos
```

### Settings
```
GET    /api/settings/sound     Get sound path
POST   /api/settings/sound     Set sound path (body: {path})
GET    /api/settings/language  Get current language
POST   /api/settings/language  Set language (body: {lang}, e.g. "zh"/"en"/"ja")
POST   /api/export             Export data (body: {format: "json"|"csv", path: "optional, plain file name inside ~/P-Todo/export only"})
```

### Priority Values
`LOW`, `MEDIUM`, `HIGH`, `URGENT`

### Examples
```bash
# Create todo
curl -X POST http://localhost:9527/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"Buy groceries","priority":"HIGH","assigneeId":"user-001"}'

# List all todos
curl http://localhost:9527/api/todos

# Toggle completion
curl -X POST http://localhost:9527/api/todos/{id}/complete
```

---

## 日本語

> ユーザーが P-Todo タスク管理アプリと操作する際に使用してください。
> トリガー：待办、任务、P-Todo、todo、task、タスク、作業、tâche、할일、Aufgabe、tarea、tarefa

**前提条件：** P-Todo アプリが起動している必要があります（ポート 9527）。`http://localhost:9527/api/health` でサービスの正常性を確認してください。

**ポート：** 9527（設定ページで変更可能、変更後は再起動が必要）
**データベース：** SQLite、`~/P-Todo/data/P-Todo.db` に配置
**ログ：** `~/P-Todo/data/P-Todo.log`
**対応言語：** zh, zh-TW, en, ja, ko, fr, de, es, pt

### ヘルスチェック
```
GET /api/health
```

### タスク管理
```
GET    /api/todos              全タスク取得
GET    /api/todos/{id}         単一タスク取得
POST   /api/todos              タスク作成（body: {title, description, priority, assigneeId, dueDate, tags}）
PUT    /api/todos/{id}         タスク更新
DELETE /api/todos/{id}         タスク削除
POST   /api/todos/{id}/complete 完了状態切替
POST   /api/todos/{id}/claim   タスクを担当（body: {userId}、担当者に設定し進行中にする）
```

### コメント
```
GET    /api/todos/{id}/comments  コメント取得
POST   /api/todos/{id}/comments  コメント追加（body: {userId, content}）
DELETE /api/comments/{id}        コメント削除
```

### ユーザー管理
```
GET    /api/users              ユーザー一覧
POST   /api/users              ユーザー作成（body: {name}）
PUT    /api/users/{id}         ユーザー更新
DELETE /api/users/{id}         ユーザー削除
```

### 統計・検索
```
GET    /api/stats              統計データ取得
GET    /api/search?q=keyword   タスク検索
```

### Settings
```
GET    /api/settings/sound     音声パス取得
POST   /api/settings/sound     音声パス設定（body: {path}）
GET    /api/settings/language  現在の言語取得
POST   /api/settings/language  言語切替（body: {lang}、例："zh"/"en"/"ja"）
POST   /api/export             データエクスポート（body: {format: "json"|"csv", path: "省略可、エクスポート先 ~/P-Todo/export 内のファイル名のみ"}）
```

### 優先度
`LOW`, `MEDIUM`, `HIGH`, `URGENT`

### 使用例
```bash
# タスク作成
curl -X POST http://localhost:9527/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"食材を買う","priority":"HIGH","assigneeId":"user-001"}'

# 全タスク取得
curl http://localhost:9527/api/todos

# 完了状態切替
curl -X POST http://localhost:9527/api/todos/{id}/complete
```

---

## 조선어

> 사용자가 P-Todo 할일 앱과 상호작용해야 할 때 이 스킬을 사용하세요.
> 트리거: 待办, 任务, P-Todo, todo, task, タスク, 作業, tâche, 할일, Aufgabe, tarea, tarefa

**전제 조건:** P-Todo 앱이 실행 중이어야 합니다 (포트 9527). `http://localhost:9527/api/health`에서 서비스 상태를 확인하세요.

**포트:** 9527 (설정에서 변경 가능, 변경 후 재시작 필요)
**데이터베이스:** SQLite, `~/P-Todo/data/P-Todo.db` 에 위치
**로그:** `~/P-Todo/data/P-Todo.log`
**지원 언어:** zh, zh-TW, en, ja, ko, fr, de, es, pt

### 상태 확인
```
GET /api/health
```

### 할일 관리
```
GET    /api/todos              모든 할일 목록
GET    /api/todos/{id}         단일 할일 조회
POST   /api/todos              할일 생성 (body: {title, description, priority, assigneeId, dueDate, tags})
PUT    /api/todos/{id}         할일 수정
DELETE /api/todos/{id}         할일 삭제
POST   /api/todos/{id}/complete 완료 상태 전환
POST   /api/todos/{id}/claim   할 일 담당 (body: {userId}, 담당 지정 후 진행 중으로 설정)
```

### 댓글
```
GET    /api/todos/{id}/comments  댓글 조회
POST   /api/todos/{id}/comments  댓글 추가 (body: {userId, content})
DELETE /api/comments/{id}        댓글 삭제
```

### 사용자 관리
```
GET    /api/users              사용자 목록
POST   /api/users              사용자 생성 (body: {name})
PUT    /api/users/{id}         사용자 수정
DELETE /api/users/{id}         사용자 삭제
```

### 통계 및 검색
```
GET    /api/stats              통계 조회
GET    /api/search?q=keyword   할일 검색
```

### 설정
```
GET    /api/settings/sound     사운드 경로 조회
POST   /api/settings/sound     사운드 경로 설정 (body: {path})
GET    /api/settings/language  현재 언어 조회
POST   /api/settings/language  언어 설정 (body: {lang}, 예: "zh"/"en"/"ja")
POST   /api/export             데이터 내보내기 (body: {format: "json"|"csv", path: "선택사항, 내보내기 폴더 ~/P-Todo/export 안의 파일 이름만 허용"})
```

### 우선순위 값
`LOW` (낮음), `MEDIUM` (보통), `HIGH` (높음), `URGENT` (긴급)

### 사용 예시
```bash
# 할일 생성
curl -X POST http://localhost:9527/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"장보기","priority":"HIGH","assigneeId":"user-001"}'

# 모든 할일 목록
curl http://localhost:9527/api/todos

# 완료 상태 전환
curl -X POST http://localhost:9527/api/todos/{id}/complete
```

---

## Français

> Utilisez cette compétence lorsque les utilisateurs ont besoin d'interagir avec l'application de tâches P-Todo.
> Déclencheurs : 待办, 任务, P-Todo, todo, task, タスク, 作業, tâche, 할일, Aufgabe, tarea, tarefa

**Prérequis :** L'application P-Todo doit être en cours d'exécution (port 9527). Vérifiez avec `http://localhost:9527/api/health`.

**Port :** 9527 (configurable dans les paramètres, redémarrage requis)
**Base de données :** SQLite, située dans `~/P-Todo/data/P-Todo.db`
**Journaux :** `~/P-Todo/data/P-Todo.log`
**Langues supportées :** zh, zh-TW, en, ja, ko, fr, de, es, pt

### Vérification de santé
```
GET /api/health
```

### Gestion des tâches
```
GET    /api/todos              Lister toutes les tâches
GET    /api/todos/{id}         Obtenir une tâche
POST   /api/todos              Créer une tâche (body: {title, description, priority, assigneeId, dueDate, tags})
PUT    /api/todos/{id}         Modifier une tâche
DELETE /api/todos/{id}         Supprimer une tâche
POST   /api/todos/{id}/complete Basculer l'achèvement
POST   /api/todos/{id}/claim   Réserver la tâche (body: {userId}, assigne et met en cours)
```

### Commentaires
```
GET    /api/todos/{id}/comments  Obtenir les commentaires
POST   /api/todos/{id}/comments  Ajouter un commentaire (body: {userId, content})
DELETE /api/comments/{id}        Supprimer un commentaire
```

### Gestion des utilisateurs
```
GET    /api/users              Lister les utilisateurs
POST   /api/users              Créer un utilisateur (body: {name})
PUT    /api/users/{id}         Modifier un utilisateur
DELETE /api/users/{id}         Supprimer un utilisateur
```

### Statistiques et recherche
```
GET    /api/stats              Obtenir les statistiques
GET    /api/search?q=keyword   Rechercher des tâches
```

### Paramètres
```
GET    /api/settings/sound     Obtenir le chemin du son
POST   /api/settings/sound     Définir le chemin du son (body: {path})
GET    /api/settings/language  Obtenir la langue actuelle
POST   /api/settings/language  Définir la langue (body: {lang}, ex: "zh"/"en"/"ja")
POST   /api/export             Exporter les données (body: {format: "json"|"csv", path: "optionnel, simple nom de fichier dans ~/P-Todo/export uniquement"})
```

### Valeurs de priorité
`LOW` (Faible), `MEDIUM` (Moyen), `HIGH` (Élevé), `URGENT` (Urgent)

### Exemples
```bash
# Créer une tâche
curl -X POST http://localhost:9527/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"Acheter des courses","priority":"HIGH","assigneeId":"user-001"}'

# Lister toutes les tâches
curl http://localhost:9527/api/todos

# Basculer l'achèvement
curl -X POST http://localhost:9527/api/todos/{id}/complete
```

---

## Deutsch

> Verwenden Sie dieses Skill, wenn Benutzer mit der P-Todo-Anwendung interagieren müssen.
> Auslöser: 待办, 任务, P-Todo, todo, task, タスク, 作業, tâche, 할일, Aufgabe, tarea, tarefa

**Voraussetzungen:** Die P-Todo-Anwendung muss laufen (Port 9527). Überprüfen Sie mit `http://localhost:9527/api/health`.

**Port:** 9527 (in den Einstellungen konfigurierbar, Neustart erforderlich)
**Datenbank:** SQLite, befindet sich unter `~/P-Todo/data/P-Todo.db`
**Logs:** `~/P-Todo/data/P-Todo.log`
**Unterstützte Sprachen:** zh, zh-TW, en, ja, ko, fr, de, es, pt

### Gesundheitsprüfung
```
GET /api/health
```

### Aufgabenverwaltung
```
GET    /api/todos              Alle Auflagen auflisten
GET    /api/todos/{id}         Einzelne Aufgabe abrufen
POST   /api/todos              Aufgabe erstellen (body: {title, description, priority, assigneeId, dueDate, tags})
PUT    /api/todos/{id}         Aufgabe bearbeiten
DELETE /api/todos/{id}         Aufgabe löschen
POST   /api/todos/{id}/complete Abschluss umschalten
POST   /api/todos/{id}/claim   Aufgabe übernehmen (body: {userId}, zuweisen und in Bearbeitung setzen)
```

### Kommentare
```
GET    /api/todos/{id}/comments  Kommentare abrufen
POST   /api/todos/{id}/comments  Kommentar hinzufügen (body: {userId, content})
DELETE /api/comments/{id}        Kommentar löschen
```

### Benutzerverwaltung
```
GET    /api/users              Benutzer auflisten
POST   /api/users              Benutzer erstellen (body: {name})
PUT    /api/users/{id}         Benutzer bearbeiten
DELETE /api/users/{id}         Benutzer löschen
```

### Statistiken und Suche
```
GET    /api/stats              Statistiken abrufen
GET    /api/search?q=keyword   Aufgaben suchen
```

### Einstellungen
```
GET    /api/settings/sound     Soundpfad abrufen
POST   /api/settings/sound     Soundpfad festlegen (body: {path})
GET    /api/settings/language  Aktuelle Sprache abrufen
POST   /api/settings/language  Sprache festlegen (body: {lang}, z.B. "zh"/"en"/"ja")
POST   /api/export             Daten exportieren (body: {format: "json"|"csv", path: "optional, nur einfacher Dateiname im Exportordner ~/P-Todo/export"})
```

### Prioritätswerte
`LOW` (Niedrig), `MEDIUM` (Mittel), `HIGH` (Hoch), `URGENT` (Dringend)

### Beispiele
```bash
# Aufgabe erstellen
curl -X POST http://localhost:9527/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"Einkaufen","priority":"HIGH","assigneeId":"user-001"}'

# Alle Aufgaben auflisten
curl http://localhost:9527/api/todos

# Abschluss umschalten
curl -X POST http://localhost:9527/api/todos/{id}/complete
```

---

## Español

> Use esta habilidad cuando los usuarios necesiten interactuar con la aplicación de tareas P-Todo.
> Activadores: 待办, 任务, P-Todo, todo, task, タスク, 作業, tâche, 할일, Aufgabe, tarea, tarefa

**Requisitos previos:** La aplicación P-Todo debe estar ejecutándose (puerto 9527). Verifique con `http://localhost:9527/api/health`.

**Puerto:** 9527 (configurable en Configuración, requiere reinicio)
**Base de datos:** SQLite, ubicada en `~/P-Todo/data/P-Todo.db`
**Registros:** `~/P-Todo/data/P-Todo.log`
**Idiomas soportados:** zh, zh-TW, en, ja, ko, fr, de, es, pt

### Verificación de salud
```
GET /api/health
```

### Gestión de tareas
```
GET    /api/todos              Listar todas las tareas
GET    /api/todos/{id}         Obtener una tarea
POST   /api/todos              Crear tarea (body: {title, description, priority, assigneeId, dueDate, tags})
PUT    /api/todos/{id}         Actualizar tarea
DELETE /api/todos/{id}         Eliminar tarea
POST   /api/todos/{id}/complete Alternar finalización
POST   /api/todos/{id}/claim   Reclamar tarea (body: {userId}, asigna y pone en progreso)
```

### Comentarios
```
GET    /api/todos/{id}/comments  Obtener comentarios
POST   /api/todos/{id}/comments  Añadir comentario (body: {userId, content})
DELETE /api/comments/{id}        Eliminar comentario
```

### Gestión de usuarios
```
GET    /api/users              Listar usuarios
POST   /api/users              Crear usuario (body: {name})
PUT    /api/users/{id}         Actualizar usuario
DELETE /api/users/{id}         Eliminar usuario
```

### Estadísticas y búsqueda
```
GET    /api/stats              Obtener estadísticas
GET    /api/search?q=keyword   Buscar tareas
```

### Configuración
```
GET    /api/settings/sound     Obtener ruta de sonido
POST   /api/settings/sound     Establecer ruta de sonido (body: {path})
GET    /api/settings/language  Obtener idioma actual
POST   /api/settings/language  Establecer idioma (body: {lang}, ej: "zh"/"en"/"ja")
POST   /api/export             Exportar datos (body: {format: "json"|"csv", path: "opcional, solo nombre de archivo dentro de ~/P-Todo/export"})
```

### Valores de prioridad
`LOW` (Bajo), `MEDIUM` (Medio), `HIGH` (Alto), `URGENT` (Urgente)

### Ejemplos
```bash
# Crear tarea
curl -X POST http://localhost:9527/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"Comprar víveres","priority":"HIGH","assigneeId":"user-001"}'

# Listar todas las tareas
curl http://localhost:9527/api/todos

# Alternar finalización
curl -X POST http://localhost:9527/api/todos/{id}/complete
```

---

## Português

> Use esta habilidade quando os usuários precisarem interagir com o aplicativo de tarefas P-Todo.
> Ativadores: 待办, 任务, P-Todo, todo, task, タスク, 作業, tâche, 할일, Aufgabe, tarea, tarefa

**Pré-requisitos:** O aplicativo P-Todo deve estar em execução (porta 9527). Verifique com `http://localhost:9527/api/health`.

**Porta:** 9527 (configurável nas Configurações, requer reinicialização)
**Banco de dados:** SQLite, localizado em `~/P-Todo/data/P-Todo.db`
**Logs:** `~/P-Todo/data/P-Todo.log`
**Idiomas suportados:** zh, zh-TW, en, ja, ko, fr, de, es, pt

### Verificação de saúde
```
GET /api/health
```

### Gerenciamento de tarefas
```
GET    /api/todos              Listar todas as tarefas
GET    /api/todos/{id}         Obter uma tarefa
POST   /api/todos              Criar tarefa (body: {title, description, priority, assigneeId, dueDate, tags})
PUT    /api/todos/{id}         Atualizar tarefa
DELETE /api/todos/{id}         Excluir tarefa
POST   /api/todos/{id}/complete Alternar conclusão
POST   /api/todos/{id}/claim   Assumir tarefa (body: {userId}, atribui e define em progresso)
```

### Comentários
```
GET    /api/todos/{id}/comments  Obter comentários
POST   /api/todos/{id}/comments  Adicionar comentário (body: {userId, content})
DELETE /api/comments/{id}        Excluir comentário
```

### Gerenciamento de usuários
```
GET    /api/users              Listar usuários
POST   /api/users              Criar usuário (body: {name})
PUT    /api/users/{id}         Atualizar usuário
DELETE /api/users/{id}         Excluir usuário
```

### Estatísticas e pesquisa
```
GET    /api/stats              Obter estatísticas
GET    /api/search?q=keyword   Pesquisar tarefas
```

### Configurações
```
GET    /api/settings/sound     Obter caminho do som
POST   /api/settings/sound     Definir caminho do som (body: {path})
GET    /api/settings/language  Obter idioma atual
POST   /api/settings/language  Definir idioma (body: {lang}, ex: "zh"/"en"/"ja")
POST   /api/export             Exportar dados (body: {format: "json"|"csv", path: "opcional, apenas nome de arquivo dentro de ~/P-Todo/export"})
```

### Valores de prioridade
`LOW` (Baixo), `MEDIUM` (Médio), `HIGH` (Alto), `URGENT` (Urgente)

### Exemplos
```bash
# Criar tarefa
curl -X POST http://localhost:9527/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"Comprar mantimentos","priority":"HIGH","assigneeId":"user-001"}'

# Listar todas as tarefas
curl http://localhost:9527/api/todos

# Alternar conclusão
curl -X POST http://localhost:9527/api/todos/{id}/complete
```
