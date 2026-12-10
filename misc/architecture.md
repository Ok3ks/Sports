# Architecture


Robin (DASA Assist) is an offline-first assistant for soldiers. It has two main parts:


- **Backend** (`backend/`): a Django app that exposes a GraphQL API, an admin console for handlers, a
 RAG pipeline (Chroma + OpenAI) and an alerting pipeline that scans incoming messages.
- **Frontend** (`flutter_ui/`): a Flutter app (Android-first) that syncs data into a local SQLite
 database. When it is online, chat goes through the backend. When it is offline, it answers on the
 device with an ONNX embedding model, an in-memory vector store and a TinyLlama GGUF model.


Supporting folders: `ai/` (fine-tuning and annotation experiments), `dasa/` (the original Streamlit
RAG prototype, now legacy), `data/fixtures/` (seed data shared by backend and app).


### Colour key


Every diagram uses the same colours:


| Colour | Meaning |
| --- | --- |
| 🟦 Blue | Flutter app (`flutter_ui/`) |
| 🟩 Green | Django backend (`backend/`) |
| 🟧 Orange | Data stores (databases, vector stores, file storage) |
| 🟪 Purple | External APIs and managed cloud services |
| 🩵 Cyan | Machine-learning models and AI components |
| 🩷 Pink | Build, CI and deployment |
| ⬜ Grey | People, or legacy and experimental code (dashed) |


---


## 1. System overview


```mermaid
flowchart LR
   classDef actor fill:#ECEFF1,stroke:#455A64,stroke-width:2px,color:#263238
   classDef mobile fill:#E3F2FD,stroke:#1E88E5,stroke-width:2px,color:#0D47A1
   classDef backend fill:#E8F5E9,stroke:#43A047,stroke-width:2px,color:#1B5E20
   classDef store fill:#FFF3E0,stroke:#FB8C00,stroke-width:2px,color:#E65100
   classDef ext fill:#F3E5F5,stroke:#8E24AA,stroke-width:2px,color:#4A148C
   classDef ai fill:#E0F7FA,stroke:#00ACC1,stroke-width:2px,color:#006064


   subgraph Users["Users"]
       Soldier(["Soldier<br/>mobile device"]):::actor
       Handler(["AI Handler / Commander<br/>web browser"]):::actor
   end


   subgraph Mobile["Flutter app · flutter_ui/"]
       UI["Screens<br/>Chat · Alerts · Maps · Documents<br/>Key Events · Profile"]:::mobile
       LocalDB[("Drift SQLite<br/>local copy of server data")]:::store
       OnDevice["On-device AI<br/>ONNX MiniLM embeddings<br/>DVDB vector store<br/>TinyLlama GGUF"]:::ai
       UI <--> LocalDB
       UI --> OnDevice
       OnDevice --> LocalDB
   end


   subgraph GCP["Google Cloud · europe-west2"]
       subgraph Run["Cloud Run · soldier-assist"]
           Django["Django 5 + Gunicorn<br/>backend/"]:::backend
           Chroma[("ChromaDB<br/>./chromadir")]:::store
           Django <--> Chroma
       end
       CloudSQL[("Cloud SQL<br/>PostgreSQL")]:::store
       GCS[("Cloud Storage<br/>media bucket")]:::store
       Secrets{{"Secret Manager<br/>django_settings"}}:::ext
   end


   subgraph External["External APIs"]
       OpenAI{{"OpenAI<br/>gpt-4o · gpt-3.5-turbo"}}:::ext
       GMaps{{"Google Maps<br/>Geocoding · Places"}}:::ext
   end


   Soldier --> UI
   Handler -->|"/admin · /api/ web chat"| Django
   UI <-->|"GraphQL over HTTPS<br/>/api/graphql/"| Django
   Django --> CloudSQL
   Django --> GCS
   Django -.->|"env at startup"| Secrets
   Django --> OpenAI
   Django --> GMaps
   UI -->|"map SDK"| GMaps


   style Users fill:transparent,stroke:#90A4AE,stroke-dasharray:5 5,color:#607D8B
   style Mobile fill:transparent,stroke:#1E88E5,stroke-width:2px,color:#1E88E5
   style GCP fill:transparent,stroke:#43A047,stroke-width:2px,color:#43A047
   style Run fill:transparent,stroke:#66BB6A,stroke-dasharray:5 5,color:#43A047
   style External fill:transparent,stroke:#8E24AA,stroke-width:2px,color:#8E24AA
```


---


## 2. Backend components


```mermaid
flowchart TB
   classDef actor fill:#ECEFF1,stroke:#455A64,stroke-width:2px,color:#263238
   classDef backend fill:#E8F5E9,stroke:#43A047,stroke-width:2px,color:#1B5E20
   classDef entry fill:#C8E6C9,stroke:#2E7D32,stroke-width:2px,color:#1B5E20
   classDef store fill:#FFF3E0,stroke:#FB8C00,stroke-width:2px,color:#E65100
   classDef ext fill:#F3E5F5,stroke:#8E24AA,stroke-width:2px,color:#4A148C
   classDef ai fill:#E0F7FA,stroke:#00ACC1,stroke-width:2px,color:#006064


   Client(["Flutter app / browser"]):::actor


   subgraph Django["Django project · backend/"]
       direction TB
       subgraph Core["core/"]
           Gunicorn["gunicorn.py · start.sh<br/>port 8080"]:::backend
           URLs["urls.py"]:::backend
           Settings["settings.py<br/>env · Secret Manager<br/>storage · Unfold theme"]:::backend
       end


       subgraph HandlerApi["handler_api/"]
           direction TB
           MW["middlewares.py<br/>LogGraphQLRequestsMiddleware"]:::backend


           subgraph Interfaces["Entry points"]
               GQL["GraphQL API<br/>schema.graphql + resolvers.py<br/>Ariadne"]:::entry
               Admin["admin.py<br/>Unfold admin console"]:::entry
               Views["views.py + templates/<br/>HTMX web chat"]:::entry
               Cmds["management/commands/<br/>simplealerts · vectoralerts · llmalerts"]:::entry
           end


           Models["models.py<br/>User · Document · DocumentChunk<br/>Place · PlaceRequest · UserLocation<br/>Conversation · Message<br/>Alert · Acknowledgement<br/>Sitrep · SitrepGeneration · ProspectiveEvent"]:::backend


           Signals["signals.py<br/>post_save / post_delete hooks"]:::backend


           subgraph Services["Service helpers"]
               LLMUtils["utils_llms.py<br/>text extraction · chunking<br/>Chroma add / query / delete<br/>OpenAI completions"]:::backend
               Utils["utils.py<br/>place search"]:::backend
               SitrepGen["Sitrep.generate_document_url<br/>python-pptx → soffice → PDF"]:::backend
           end
       end
   end


   subgraph Stores["Storage"]
       PG[("PostgreSQL<br/>Cloud SQL")]:::store
       Chroma[("ChromaDB<br/>collection: documents")]:::store
       Media[("Media storage<br/>GCS in prod · ./media in dev")]:::store
   end


   subgraph Ext["External and ML"]
       OpenAI{{"OpenAI API"}}:::ext
       GMaps{{"Google Maps API"}}:::ext
       ST["sentence-transformers<br/>all-MiniLM-L6-v2 (local)"]:::ai
   end


   Client --> Gunicorn --> URLs --> MW
   Settings -.-> URLs
   MW --> GQL
   MW --> Admin
   MW --> Views
   GQL --> Models
   Admin --> Models
   Views --> Models
   Models --> PG
   Models -->|"Document.save()"| LLMUtils
   Models --> SitrepGen --> Media
   Models -->|"file uploads"| Media
   Models -.->|"triggers"| Signals
   Signals --> LLMUtils
   Signals --> Utils
   Signals --> Cmds
   Signals -->|"LangChain ChatOpenAI gpt-4o"| OpenAI
   LLMUtils --> Chroma
   LLMUtils --> OpenAI
   Utils --> OpenAI
   Utils --> GMaps
   Cmds --> ST
   Cmds --> OpenAI


   style Django fill:transparent,stroke:#43A047,stroke-width:2px,color:#43A047
   style Core fill:transparent,stroke:#81C784,stroke-dasharray:5 5,color:#43A047
   style HandlerApi fill:transparent,stroke:#81C784,stroke-dasharray:5 5,color:#43A047
   style Interfaces fill:transparent,stroke:#A5D6A7,stroke-dasharray:3 3,color:#43A047
   style Services fill:transparent,stroke:#A5D6A7,stroke-dasharray:3 3,color:#43A047
   style Stores fill:transparent,stroke:#FB8C00,stroke-width:2px,color:#FB8C00
   style Ext fill:transparent,stroke:#8E24AA,stroke-width:2px,color:#8E24AA
```


### Backend URL map


| Path | Handler | Purpose |
| --- | --- | --- |
| `/admin/` | Django admin (Unfold theme "Robin") | Handlers manage users, documents, places, alerts, sitreps |
| `/admin/doc/` | admindocs | Auto-generated model docs |
| `/api/graphql/` | `ariadne_django.GraphQLView` | Main API for the Flutter app |
| `/api/` … `/api/chat/<user>/<conv>/` | `views.py` | Server-rendered HTMX chat UI |
| `/api/messages/` | `MessageListView` | Message list view |
| `/api-auth/` | DRF auth views | Login for the browsable API |


### Signal-driven side effects (`signals.py`)


| Trigger | Effect |
| --- | --- |
| `post_save` on `PlaceRequest` (created) | OpenAI categorises the query, Google Maps geocodes and searches, then `Place` rows are bulk-created |
| `post_delete` on `Document` | Deletes the document's chunks from Chroma |
| `post_save` on `Message` (human sender) | Runs the alert pipeline: keyword, then vector similarity, then LLM |
| `post_save` on `Message` (1:1 with AI, or `@robin` in a group) | Builds a RAG prompt and saves the AI's reply as a new `Message` |


---


## 3. Backend data model


```mermaid
erDiagram
   USER ||--o{ DOCUMENT : authors
   USER ||--o{ USER_LOCATION : reports
   USER ||--o{ SITREP : sends
   USER ||--o{ ALERT : raises
   USER ||--o{ ACKNOWLEDGEMENT : makes
   USER }o--o{ CONVERSATION : participates
   USER ||--o{ MESSAGE : "sends (from_user)"
   USER ||--o{ MESSAGE : "receives (to_user)"
   CONVERSATION ||--o{ MESSAGE : contains
   ALERT ||--o{ ACKNOWLEDGEMENT : "acknowledged by"
   DOCUMENT ||--o{ DOCUMENT_CHUNK : "split into"
   SITREP ||--o{ SITREP_GENERATION : "rendered as"


   USER {
       uuid id PK
       string username
       bool is_ai
       bool admin
       string service_number
       enum team "ALPHA | BRAVO | CHARLIE"
       enum role "INFANTRY | AI_HANDLER | COMMANDER"
   }
   DOCUMENT {
       uuid id PK
       uuid author_id FK
       file pdf_document "pdf, docx, pptx..."
       text title "LLM-generated"
       text summary "LLM-generated"
       text content "extracted text"
       enum minimum_clearance_required
       composite credibility_rating "source reliability + info credibility"
       text embeddings
   }
   DOCUMENT_CHUNK {
       text chunk_id "docid_i"
       uuid doc_id FK
       text content
       text embeddings "mirrors Chroma"
       text filename
       datetime created_at
   }
   CONVERSATION {
       uuid id PK
       text participant_list
   }
   MESSAGE {
       uuid id PK
       uuid conversation_id FK
       uuid from_user_id FK
       uuid to_user_id FK
       text message_text
       bool sender_is_ai
       datetime timestamp
   }
   ALERT {
       uuid id PK
       uuid sender_id FK
       enum alert_type "informational | warning | error"
       text alert_text
   }
   ACKNOWLEDGEMENT {
       uuid id PK
       uuid alert_id FK
       uuid user_id FK
       datetime acknowledged_at
   }
   USER_LOCATION {
       int id PK
       uuid sender_id FK
       float latitude
       float longitude
       float heading
       bool is_mock
   }
   SITREP {
       uuid id PK
       uuid sender_id FK
       text message
       text location
       text action
   }
   SITREP_GENERATION {
       int id PK
       uuid sitrep_id FK
       file pptx
       file pdf
   }
   PLACE {
       int id PK
       float latitude
       float longitude
       string name
       enum place_type "LandmarkChoices"
   }
   PLACE_REQUEST {
       int id PK
       string query
       string location
       int radius
   }
   PROSPECTIVE_EVENT {
       uuid id PK
       text content
       string summary
       datetime predicted_time
   }
```


`PLACE_REQUEST` creates `PLACE` rows through a signal. It has no foreign key to `PLACE`.
`PROSPECTIVE_EVENT` stands alone and is read by the app's Key Events screen.


---


## 4. Backend flows


### 4a. Document ingestion (RAG knowledge base)


```mermaid
sequenceDiagram
   autonumber
   actor H as Handler
   box rgba(67,160,71,0.12) Django backend
       participant A as Django Admin
       participant D as Document.save()
       participant X as utils_llms
   end
   box rgba(251,140,0,0.12) Storage
       participant M as Media storage
       participant PG as PostgreSQL
       participant C as ChromaDB
   end
   box rgba(142,36,170,0.12) External
       participant O as OpenAI gpt-4o
   end


   H->>A: Upload PDF / DOCX
   A->>D: save_model() sets author
   D->>M: store file
   D->>PG: insert Document
   D->>X: extract_text_from_file()
   Note right of X: pypdf / python-docx
   X-->>D: content
   rect rgba(142,36,170,0.08)
       D->>O: "short concise title"
       O-->>D: title
       D->>O: "one paragraph summary"
       O-->>D: summary
   end
   D->>PG: update title, summary, content
   D->>X: chunk_and_embed_text()
   Note right of X: 1000-char chunks, 200 overlap<br/>Chroma default MiniLM embedder
   X->>C: add(ids = docid_i, embeddings, chunks)
   D->>PG: create DocumentChunk rows
   Note over D,PG: DocumentChunk mirrors Chroma so the<br/>mobile app can sync embeddings
```


### 4b. Message: AI reply and alert pipeline


```mermaid
sequenceDiagram
   autonumber
   box rgba(30,136,229,0.12) Clients
       participant App as Flutter / Web chat
   end
   box rgba(67,160,71,0.12) Django backend
       participant G as GraphQL createMessage
       participant S as signals.py
   end
   box rgba(251,140,0,0.12) Storage
       participant PG as PostgreSQL
       participant C as ChromaDB
   end
   box rgba(142,36,170,0.12) AI services
       participant O as OpenAI
       participant ST as SentenceTransformer
   end


   App->>G: createConversation + createMessage
   G->>PG: insert Message
   PG-->>S: post_save(Message)


   par AI reply: 1:1 with Robin, or "@robin" in a group
       S->>PG: load conversation history + all Places
       S->>C: query_chroma(message, n=20)
       C-->>S: relevant chunks
       S->>O: ChatOpenAI gpt-4o
       Note right of S: system prompt + places<br/>+ knowledge base + history
       O-->>S: reply
       S->>PG: insert AI Message
   and Alert pipeline: human messages only
       S->>S: simplealerts: keyword match
       S->>ST: vectoralerts: cosine similarity > 0.5
       S->>O: llmalerts: gpt-3.5-turbo "is this an alert?"
       S->>PG: insert Alert rows
   end


   loop app polls
       App->>G: messages(since) / alerts
       G-->>App: new AI message + alerts
   end
```


In the code these two receivers run one after the other, synchronously, inside the request. The
diagram draws them as `par` because they don't depend on each other.


### 4c. Place discovery and SitRep export


```mermaid
flowchart LR
   classDef actor fill:#ECEFF1,stroke:#455A64,stroke-width:2px,color:#263238
   classDef backend fill:#E8F5E9,stroke:#43A047,stroke-width:2px,color:#1B5E20
   classDef store fill:#FFF3E0,stroke:#FB8C00,stroke-width:2px,color:#E65100
   classDef ext fill:#F3E5F5,stroke:#8E24AA,stroke-width:2px,color:#4A148C


   subgraph Places["Place discovery"]
       direction LR
       PR(["Admin creates PlaceRequest<br/>query · location · radius"]):::actor --> Sig["post_save signal"]:::backend
       Sig --> Cat{{"OpenAI<br/>categorise query"}}:::ext
       Sig --> Geo{{"Google Maps<br/>geocode location"}}:::ext
       Geo --> Search{{"Google Places search<br/>paginated"}}:::ext
       Cat --> Bulk[("Place rows<br/>PostgreSQL")]:::store
       Search --> Bulk
   end


   subgraph Sitrep["SitRep export"]
       direction LR
       M1(["GraphQL<br/>createSitrepDocument"]):::actor --> PPTX["python-pptx<br/>fills template.pptx"]:::backend
       PPTX --> PDF["soffice<br/>--convert-to pdf"]:::backend
       PDF --> SG[("SitrepGeneration<br/>pptx + pdf in media")]:::store
       SG --> URL(["absolute media URL<br/>returned to caller"]):::actor
   end


   style Places fill:transparent,stroke:#43A047,stroke-width:2px,color:#43A047
   style Sitrep fill:transparent,stroke:#43A047,stroke-width:2px,color:#43A047
```


---


## 5. Frontend (Flutter app)


```mermaid
flowchart TB
   classDef mobile fill:#E3F2FD,stroke:#1E88E5,stroke-width:2px,color:#0D47A1
   classDef screen fill:#BBDEFB,stroke:#1565C0,stroke-width:2px,color:#0D47A1
   classDef backend fill:#E8F5E9,stroke:#43A047,stroke-width:2px,color:#1B5E20
   classDef store fill:#FFF3E0,stroke:#FB8C00,stroke-width:2px,color:#E65100
   classDef ext fill:#F3E5F5,stroke:#8E24AA,stroke-width:2px,color:#4A148C
   classDef ai fill:#E0F7FA,stroke:#00ACC1,stroke-width:2px,color:#006064


   subgraph Boot["Startup · main.dart"]
       Env["Load .flutter.env<br/>OpenAI + Maps keys"]:::mobile
       Init["Log.init · pullUsers<br/>storage permission · landscape lock"]:::mobile
       DBInit["AppDatabase.initializeDatabase()<br/>insertFixtures() + startSync()"]:::mobile
   end


   subgraph Router["Screens · GoRouter"]
       R0["LoginCheck<br/>route: /"]:::screen
       R1["ChatApp<br/>route: /home"]:::screen
       R2["AlertsApp<br/>route: /alerts"]:::screen
       R3["MapsApp<br/>route: /maps"]:::screen
       R4["DocumentsApp<br/>route: /documents"]:::screen
       R5["KeyEvents<br/>route: /key_events"]:::screen
       R6["ProfileApp<br/>route: /profile"]:::screen
   end


   subgraph State["State · providers.dart"]
       Prov["Riverpod FutureProviders<br/>docs · places · alerts · events<br/>currentUser · isAdmin · aiUser<br/>activeConversation · isAiChat"]:::mobile
       Online["onlineProvider<br/>internet_connection_checker_plus"]:::mobile
   end


   subgraph Data["Data layer · lib/Database/"]
       Drift[("Drift SQLite<br/>User · Document · DocumentChunks<br/>Messages · Alerts · Places<br/>Sitrep · ProspectiveEvent")]:::store
       Fix["insert_fixtures.dart<br/>assets/fixtures/*.json"]:::mobile
       Sync["dbsync.dart<br/>startSync()"]:::mobile
       Pull["pull_*.dart<br/>users · messages · alerts<br/>events · places · documentChunks"]:::mobile
       Push["push_messages.dart<br/>createConversation + createMessage"]:::mobile
       GQLc["graphql_and_schemas.dart<br/>GraphQLClient + query strings"]:::mobile
   end


   subgraph SLM["On-device AI · lib/slms/"]
       Tok["HFTokenizer<br/>FFI libhftokenizer.so"]:::ai
       Emb["SentenceEmbedding<br/>ONNX model.onnx"]:::ai
       VDB["DVDB vector store<br/>built in an Isolate"]:::ai
       LLM["aub_ai talkAsync<br/>TinyLlama 1.1B GGUF · ChatML"]:::ai
   end


   subgraph Device["Device services"]
       STT{{"speech_to_text"}}:::ext
       Loc{{"location"}}:::ext
       GMap{{"google_maps_flutter"}}:::ext
   end


   Backend["Django GraphQL API"]:::backend


   Env --> Init --> DBInit
   DBInit --> Fix --> Drift
   DBInit --> Sync --> Pull
   Router --> Prov
   Prov --> Drift
   R1 --> Online
   R1 -->|"online"| Push
   R1 -->|"offline"| Emb
   R1 --> STT
   R1 -->|"sync button"| Pull
   R3 --> GMap
   R3 --> Loc
   R3 -->|"Isolate.run(pullPlaces)"| Pull
   Pull --> GQLc
   Push --> GQLc
   GQLc <-->|"HTTPS"| Backend
   Pull -->|"upsert"| Drift
   Push -->|"mark synced"| Drift
   Tok --> Emb --> VDB
   Drift -->|"DocumentChunks"| VDB
   VDB -->|"top-3 chunks"| LLM
   LLM -->|"insert AI message"| Drift


   style Boot fill:transparent,stroke:#1E88E5,stroke-dasharray:5 5,color:#1E88E5
   style Router fill:transparent,stroke:#1565C0,stroke-width:2px,color:#1E88E5
   style State fill:transparent,stroke:#1E88E5,stroke-dasharray:5 5,color:#1E88E5
   style Data fill:transparent,stroke:#1E88E5,stroke-width:2px,color:#1E88E5
   style SLM fill:transparent,stroke:#00ACC1,stroke-width:2px,color:#00ACC1
   style Device fill:transparent,stroke:#8E24AA,stroke-dasharray:5 5,color:#8E24AA
```


### 5a. Chat: online vs offline (`chat_with_ai.dart`)


```mermaid
sequenceDiagram
   autonumber
   actor U as Soldier
   box rgba(30,136,229,0.12) Flutter app
       participant UI as Chat screen
       participant Net as onlineProvider
       participant DB as Drift SQLite
   end
   box rgba(0,172,193,0.12) On-device AI
       participant V as DVDB + ONNX embedder
       participant L as TinyLlama
   end
   box rgba(67,160,71,0.12) Backend
       participant API as Django GraphQL
   end


   U->>UI: type or speak a query
   UI->>DB: insert Message (synced = false)
   UI->>Net: hasInternetAccess?
   alt Online
       rect rgba(67,160,71,0.08)
           UI->>API: createConversation + createMessage
           API-->>UI: ok
           UI->>DB: mark message synced
           Note over UI: wait ~10 s
           loop until the reply arrives
               UI->>API: messages(since, user)
               API-->>UI: AI reply (server-side RAG)
               UI->>DB: upsert messages
           end
       end
   else Offline
       rect rgba(0,172,193,0.08)
           UI->>V: loadVDb() from DocumentChunks
           UI->>V: encode(query), search top 3
           V-->>UI: similar chunks
           UI->>L: talkAsync(ChatML prompt + chunks)
           L-->>UI: streamed tokens
           UI->>DB: insert AI Message locally
       end
   end
   DB-->>UI: providers refresh the view
```


### 5b. GraphQL operations used by the app


| Direction | Operation | Called from |
| --- | --- | --- |
| Pull | `users` | `pull_users.dart` (startup, login loop) |
| Pull | `messages(since, fromUserId, toUserId)` | `pull_messages.dart` (sync, chat polling) |
| Pull | `alerts` | `pull_alerts.dart` |
| Pull | `prospectiveEvents` | `pull_events.dart` (Key Events) |
| Pull | `places` | `pull_places.dart` (Maps, in an isolate) |
| Pull | `documentChunks(since)`, `documentChunksCount` | `pull_documentChunks.dart` (sync button) |
| Push | `createConversation`, `createMessage` | `push_messages.dart` |


---


## 6. Build, deploy and tooling


```mermaid
flowchart LR
   classDef actor fill:#ECEFF1,stroke:#455A64,stroke-width:2px,color:#263238
   classDef mobile fill:#E3F2FD,stroke:#1E88E5,stroke-width:2px,color:#0D47A1
   classDef backend fill:#E8F5E9,stroke:#43A047,stroke-width:2px,color:#1B5E20
   classDef store fill:#FFF3E0,stroke:#FB8C00,stroke-width:2px,color:#E65100
   classDef ext fill:#F3E5F5,stroke:#8E24AA,stroke-width:2px,color:#4A148C
   classDef build fill:#FCE4EC,stroke:#D81B60,stroke-width:2px,color:#880E4F


   Dev(["Developer"]):::actor
   GH["GitHub<br/>CoefficientSystems/dasa"]:::build
   CI["GitHub Actions · main.yaml<br/>Poetry install · Dart · pre-commit"]:::build


   subgraph CB["Cloud Build · cloudmigrate.yaml"]
       direction TB
       S1["Pull :latest for cache"]:::build --> S2["docker build<br/>Ubuntu 24.04 + Python + LibreOffice"]:::build
       S2 --> S3["Push image"]:::build
       S3 --> S4["manage.py migrate<br/>via Cloud SQL proxy"]:::build
       S4 --> S5["createsuperuser"]:::build
   end


   GCR[("Container Registry<br/>gcr.io/soldier-assist")]:::store
   CR["Cloud Run<br/>soldier-assist"]:::backend
   SQL[("Cloud SQL Postgres")]:::store
   Bucket[("GCS media bucket")]:::store
   SM{{"Secret Manager"}}:::ext
   APK["Android APK<br/>drift codegen via build_runner<br/>GGUF side-loaded to Downloads"]:::mobile


   Dev -->|"git push"| GH --> CI
   Dev -->|"gcloud builds submit"| CB
   S3 --> GCR
   Dev -->|"gcloud run deploy"| CR
   GCR --> CR
   CR --- SQL
   CR --- Bucket
   CR --- SM
   Dev -->|"flutter build"| APK
   APK -->|"GraphQL · Constants.apiUrl"| CR


   style CB fill:transparent,stroke:#D81B60,stroke-width:2px,color:#D81B60
```


---


## 7. Supporting and legacy code


```mermaid
flowchart LR
   classDef backend fill:#E8F5E9,stroke:#43A047,stroke-width:2px,color:#1B5E20
   classDef mobile fill:#E3F2FD,stroke:#1E88E5,stroke-width:2px,color:#0D47A1
   classDef store fill:#FFF3E0,stroke:#FB8C00,stroke-width:2px,color:#E65100
   classDef legacy fill:#FAFAFA,stroke:#9E9E9E,stroke-width:2px,stroke-dasharray:4 3,color:#616161


   subgraph AI["ai/ · experiments"]
       Q["qa.py<br/>Prodigy QA annotation via gpt-4o"]:::legacy
       T["tune.py<br/>Haystack pipeline demo"]:::legacy
       PDF["convert_pdf.py"]:::legacy
       Compose["docker-compose.yml<br/>Haystack annotation tool + Postgres"]:::legacy
       Data[("*.jsonl datasets")]:::store
   end


   subgraph Legacy["dasa/ · Streamlit prototype"]
       App["app.py<br/>Whisper voice + OpenAI + local Chroma"]:::legacy
       Arch["archive/<br/>langchain · openai · translator demos"]:::legacy
   end


   Fixtures[("data/fixtures/*.json")]:::store
   Backend["backend<br/>manage.py loaddata"]:::backend
   FlutterAssets["flutter_ui/assets/fixtures"]:::mobile


   Fixtures --> Backend
   Fixtures --> FlutterAssets
   App -.->|"HTTP pull · old /api/pull/"| Backend
   Q --> Data


   style AI fill:transparent,stroke:#9E9E9E,stroke-dasharray:5 5,color:#757575
   style Legacy fill:transparent,stroke:#9E9E9E,stroke-dasharray:5 5,color:#757575
```




