# 05. 관계형 데이터베이스 종류 (Types of RDBMS)

## 1. Oracle Database

### 한국어

- 대표적인 상용 관계형 데이터베이스 관리 시스템
- 데이터 관리, 보안, 고가용성 등 다양한 기능을 제공
- 대기업, 금융기관 등 복잡한 기업 시스템에서 활용
- 라이선스 비용과 운영에 필요한 전문성을 고려해야 함

### 日本語

- 代表的な商用の関係データベース管理システム。
- データ管理、セキュリティ、高可用性など、様々な機能を提供する。
- 大企業や金融機関などの複雑な企業システムで活用される。
- ライセンス費用や運用に必要な専門性を考慮する必要がある。

## 2. MySQL

### 한국어

- 대표적인 오픈 소스 관계형 데이터베이스 관리 시스템
- 사용 편의성이 높으며 웹 애플리케이션에서 널리 활용됨
- 문서와 커뮤니티가 풍부하여 학습하기 쉬움
- 무료 Community Edition과 유료 Enterprise Edition을 제공
- 최초 MySQL AB에서 개발되었으며 Sun Microsystems를 거쳐 Oracle에 인수됨

### 日本語

- 代表的なオープンソースの関係データベース管理システム。
- 利便性が高く、Webアプリケーションで広く活用されている。
- ドキュメントやコミュニティが充実しており、学習しやすい。
- 無料のCommunity Editionと有償のEnterprise Editionを提供する。
- 当初はMySQL ABによって開発され、Sun Microsystemsを経てOracleに買収された。

## 3. PostgreSQL

### 한국어

- 오픈 소스 관계형 데이터베이스 관리 시스템
- 표준 SQL과 복잡한 쿼리 처리 기능을 폭넓게 지원
- 다양한 데이터 타입과 확장 기능을 제공
- 복잡한 데이터 처리 및 분석이 필요한 시스템에 활용 가능

### 日本語

- オープンソースの関係データベース管理システム。
- 標準SQLや複雑なクエリの処理機能を幅広くサポートする。
- 様々なデータ型や拡張機能を提供する。
- 複雑なデータ処理や分析が必要なシステムで活用できる。

## 4. Microsoft SQL Server

### 한국어

- Microsoft에서 개발한 관계형 데이터베이스 관리 시스템
- .NET 등 Microsoft 기술과의 연동에 적합
- 데이터 관리, 분석 및 관리 도구를 제공
- 기업의 업무 시스템에서 활용됨

### 日本語

- Microsoftによって開発された関係データベース管理システム。
- .NETなどのMicrosoftの技術との連携に適している。
- データ管理、分析および管理ツールを提供する。
- 企業の業務システムで活用されている。

## 5. MariaDB

### 한국어

- MySQL에서 파생된 오픈 소스 관계형 데이터베이스 관리 시스템
- MySQL과 많은 SQL 문법 및 기능이 호환됨
- MySQL과 별도로 독자적인 기능을 발전시키고 있음
- 제품 및 버전에 따라 호환되지 않는 기능도 존재함

### 日本語
- MySQLから派生したオープンソースの関係データベース管理システム。
- MySQLとの間で、多くのSQL構文や機能に互換性がある。
- MySQLとは別に、独自の機能を発展させている。
- 製品やバージョンによって、互換性のない機能も存在する。

## 6. H2 Database & SQLite

### 한국어

- 애플리케이션 내부에서 실행되는 내장형 데이터베이스로 활용 가능
- 별도의 데이터베이스 서버 없이 사용할 수 있음
- H2는 Java 기반 애플리케이션의 개발 및 테스트에 활용됨
- SQLite는 모바일 애플리케이션이나 로컬 데이터 저장에 활용됨

### 日本語

- アプリケーション内部で動作する組み込み型データベースとして活用できる。
- 別途データベースサーバーを用意せずに使用できる。
- H2はJavaベースのアプリケーションの開発やテストに活用される。
- SQLiteはモバイルアプリケーションやローカルデータの保存に活用される。

### Example

Client-Server Database

Application
    |
    | Database Connection
    v
MySQL Server

Embedded Database

Application
    |
    └── Embedded Database

## 7. RDBMS의 호환성과 SQL 표준 (SQL Standards)

### 한국어

- ANSI와 ISO에서 SQL의 표준 문법을 정의
- 여러 RDBMS는 공통적으로 표준 SQL을 지원함
- SELECT, INSERT, UPDATE, DELETE 등의 기본 문법은 대부분 유사함
- 각 RDBMS는 독자적인 함수, 데이터 타입, 확장 문법 등을 제공
- 하나의 RDBMS를 학습하면 다른 RDBMS를 학습하는 데 도움이 됨

### 日本語

- ANSIとISOによってSQLの標準構文が定義されている。
- 様々なRDBMSは、共通して標準SQLをサポートする。
- SELECT、INSERT、UPDATE、DELETEなどの基本構文は多くのRDBMSで類似している。
- 各RDBMSは独自の関数、データ型、拡張構文などを提供する。
- 一つのRDBMSを学習することで、他のRDBMSの学習にも役立つ。

### Example

대부분의 RDBMS에서 공통으로 사용할 수 있는 기본 SQL
多くのRDBMSで共通して使用できる基本的なSQL

```sql
SELECT * FROM customers;

INSERT INTO customers (id, name)
VALUES (1, 'JIHUN');

UPDATE customers
SET name = 'MINJI'
WHERE id = 1;

DELETE FROM customers
WHERE id = 1;
```

### SQL Dialect

MySQL / PostgreSQL

```sql
SELECT *
FROM customers
ORDER BY id
LIMIT 5;
```

Microsoft SQL Server

```sql
SELECT TOP (5) *
FROM customers
ORDER BY id;
```

- 동일한 목적의 SQL이라도 RDBMS에 따라 문법이 다를 수 있음
- 이러한 제품별 SQL 문법의 차이를 SQL Dialect라고 함
- 표준 SQL을 이해하면 다른 RDBMS를 학습할 때도 활용할 수 있음

- 同じ目的のSQLでも、RDBMSによって構文が異なる場合がある。
- このような製品ごとのSQL構文の違いをSQL方言（SQL Dialect）という。
- 標準SQLを理解すれば、他のRDBMSを学習する際にも活用できる。

## 8. 일본어 IT 용어

| 한국어 | 일본어 | 읽기 |
|---|---|---|
| 관계형 데이터베이스 | 関係データベース | かんけいデータベース |
| 제품 | 製品 | せいひん |
| 상용 | 商用 | しょうよう |
| 오픈 소스 | オープンソース | オープンソース |
| 라이선스 | ライセンス | ライセンス |
| 유료 | 有料 | ゆうりょう |
| 무료 | 無料 | むりょう |
| 비용 | 費用 | ひよう |
| 안정성 | 安定性 | あんていせい |
| 성능 | 性能 | せいのう |
| 전문성 | 専門性 | せんもんせい |
| 금융권 | 金融業界 | きんゆうぎょうかい |
| 대기업 | 大企業 | だいきぎょう |
| 확장성 | 拡張性 | かくちょうせい |
| 기술 지원 | 技術支援 | ぎじゅつしえん |
| 사용 편의성 | 使いやすさ | つかいやすさ |
| 통합 | 統合 | とうごう |
| 호환성 | 互換性 | ごかんせい |
| 파생 | 派生 | はせい |
| 내장형 | 組み込み型 | くみこみがた |
| 경량 | 軽量 | けいりょう |
| 인수 | 買収 | ばいしゅう |
| 표준 | 標準 | ひょうじゅん |
| 준수 | 準拠 | じゅんきょ |
| 공통 | 共通 | きょうつう |
| 고유 | 固有 | こゆう |
| 문법 | 構文 | こうぶん |
| SQL 방언 | SQL方言 | SQLほうげん |

## Summary

- Oracle Database: 다양한 기능과 안정성을 제공하는 대표적인 상용 RDBMS
- MySQL: 웹 애플리케이션에서 널리 활용되는 오픈 소스 RDBMS
- PostgreSQL: 표준 SQL 지원과 확장성이 뛰어난 오픈 소스 RDBMS
- Microsoft SQL Server: Microsoft 기술 환경과의 연동에 강점을 가진 RDBMS
- MariaDB: MySQL에서 파생된 오픈 소스 RDBMS
- H2와 SQLite: 내장형 데이터베이스로 활용할 수 있는 경량 데이터베이스
- RDBMS는 표준 SQL을 기반으로 하지만 제품별 고유 기능과 문법이 존재
- 하나의 RDBMS를 제대로 학습하면 다른 RDBMS를 학습하는 데 도움이 됨

- Oracle Database：様々な機能と安定性を提供する代表的な商用RDBMS。
- MySQL：Webアプリケーションで広く活用されるオープンソースRDBMS。
- PostgreSQL：標準SQLへの対応と拡張性に優れたオープンソースRDBMS。
- Microsoft SQL Server：Microsoftの技術環境との連携に強みを持つRDBMS。
- MariaDB：MySQLから派生したオープンソースRDBMS。
- H2とSQLite：組み込み型データベースとして活用できる軽量なデータベース。
- RDBMSは標準SQLを基盤とするが、製品ごとに固有の機能や構文が存在する。
- 一つのRDBMSをしっかり学習することは、他のRDBMSを学習する際にも役立つ。

