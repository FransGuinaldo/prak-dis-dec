# Laporan Praktikum Modul 9

| | |
|---|---|
| **Mata Kuliah / Praktikum** | Praktikum Sistem Terdistribusi dan Terdesentralisasi |
| **Modul** | Modul 9: Arsitektur Microservices untuk Sistem Terdistribusi (GraphQL dan gRPC) |
| **Nama** | Francisco G I dc Corbafo |
| **NIM** | 255410003 |
| **Program Studi** | Informatika|
| **Dosen Pengampu** | Dr. Bambang Purnomosidi D. P. |
| **Lingkungan** | Ubuntu, Python 3.14.5 (dikelola `uv` 0.13.10), SQLite 3.46.1 |

---

## 1. Tujuan

1. Membangun server dan client **GraphQL** menggunakan Strawberry dan gql.
2. Membangun server dan client **gRPC** menggunakan `service.proto` yang dikompilasi menjadi stub Python.
3. Mengakses tabel SQLite `sdm` dari kedua layanan tersebut.
4. Memenuhi tugas: tabel dengan 1 primary key dan tipe data INT, CHAR, VARCHAR, BOOLEAN, dan FLOAT.

## 2. Ringkasan Pengerjaan

- Semua file dibuat lewat terminal dengan perintah `cat > file << 'EOF'` (tanpa `nano`).
- Database asli `modul08/src/departemen-sdm.db` **tidak diubah**. Database disalin ke folder praktikum, lalu kolom `aktif` dan `gaji` ditambahkan pada salinan.
- Struktur direktori:

```
praktikum/src/
├── graphql/
│   ├── server/   (graphql-server.py, departemen-sdm.db)
│   └── client/   (graphql-client.py)
└── grpc/
    ├── server/   (service.proto, service_pb2*.py, server.py, departemen-sdm.db)
    └── client/   (service.proto, service_pb2*.py, client.py)
```

<img width="516" height="829" alt="image" src="https://github.com/user-attachments/assets/13ef39de-722a-4bfa-bf85-9cf8c5514b06" />


### Skema tabel akhir

```sql
CREATE TABLE sdm (id INTEGER PRIMARY KEY, npp CHAR(6), nama VARCHAR(50),
                  aktif BOOLEAN NOT NULL DEFAULT 1, gaji FLOAT NOT NULL DEFAULT 0);
```

| Tipe data | Kolom |
|---|---|
| INT | `id` (primary key) |
| CHAR | `npp` |
| VARCHAR | `nama` |
| BOOLEAN | `aktif` |
| FLOAT | `gaji` |

---

<img width="1498" height="575" alt="image" src="https://github.com/user-attachments/assets/f599fc33-3513-42e6-80f4-443699af67f7" />


## 3. Terminal 1: Persiapan dan Server GraphQL

Isi: instalasi `sqlite3` dan `uv`, struktur direktori, database sementara, venv server GraphQL, kendala `typer`, kendala field `aktif`/`gaji`, dan server berhasil berjalan.

```text
guinaldoinacio@corbafo:~$ sudo apt update
sudo apt install -y curl sqlite3

# install uv
curl -LsSf https://astral.sh/uv/install.sh | sh
source ~/.bashrc
uv --version
[sudo: authenticate] Password:
Hit:1 http://security.ubuntu.com/ubuntu resolute-security InRelease
Hit:2 http://archive.ubuntu.com/ubuntu resolute InRelease
Hit:3 http://archive.ubuntu.com/ubuntu resolute-updates InRelease
Hit:4 http://archive.ubuntu.com/ubuntu resolute-backports InRelease
5 packages can be upgraded. Run 'apt list --upgradable' to see them.
curl is already the newest version (8.18.0-1ubuntu2.8).
Upgrading:
  libsqlite3-0  libsqlite3-dev  sqlite3

Summary:
  Upgrading: 3, Installing: 0, Removing: 0, Not Upgrading: 2
  Download size: 1801 kB
  Space needed: 0 B / 1020 GB available

Get:1 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libsqlite3-dev amd64 3.46.1-9ubuntu0.4 [932 kB]
Get:2 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 sqlite3 amd64 3.46.1-9ubuntu0.4 [149 kB]
Get:3 http://archive.ubuntu.com/ubuntu resolute-updates/main amd64 libsqlite3-0 amd64 3.46.1-9ubuntu0.4 [720 kB]
Fetched 1801 kB in 2s (900 kB/s)
Setting up libsqlite3-0:amd64 (3.46.1-9ubuntu0.4) ...
Setting up libsqlite3-dev:amd64 (3.46.1-9ubuntu0.4) ...
Setting up sqlite3 (3.46.1-9ubuntu0.4) ...
downloading uv 0.13.10 x86_64-unknown-linux-gnu
installing to /home/guinaldoinacio/.local/bin
  uv
  uvx
everything's installed!
uv 0.13.10 (x86_64-unknown-linux-gnu)
guinaldoinacio@corbafo:~$ mkdir -p ~/praktikum/src/{graphql,grpc}/{server,client}
cd ~/praktikum/src
guinaldoinacio@corbafo:~/praktikum/src$ cp /lokasi/departemen-sdm.db ~/praktikum/src/graphql/server/
cp /lokasi/departemen-sdm.db ~/praktikum/src/grpc/server/
cp: cannot stat '/lokasi/departemen-sdm.db': No such file or directory
cp: cannot stat '/lokasi/departemen-sdm.db': No such file or directory
guinaldoinacio@corbafo:~/praktikum/src$ cd ~/praktikum/src/graphql/server
sqlite3 departemen-sdm.db "
CREATE TABLE sdm (
  id INTEGER PRIMARY KEY,
  npp VARCHAR NOT NULL,
  nama VARCHAR NOT NULL
);
INSERT INTO sdm (npp, nama) VALUES
  ('112233', 'Karyawan 1'),
  ('223344', 'Karyawan 2'),
  ('334455', 'Karyawan 3');
"
sqlite3 departemen-sdm.db "SELECT * FROM sdm;"
cp departemen-sdm.db ~/praktikum/src/grpc/server/
1|112233|Karyawan 1
2|223344|Karyawan 2
3|334455|Karyawan 3
guinaldoinacio@corbafo:~/praktikum/src/graphql/server$ cd ~/praktikum/src/graphql/server
uv python pin cpython-3.14.5-linux-x86_64-gnu --managed-python
uv venv
source .venv/bin/activate

cat > requirements.txt << 'EOF'
strawberry-graphql[debug-server]
sqlmodel
EOF

uv pip install -r requirements.txt
Pinned `.python-version` to `cpython-3.14.5-linux-x86_64-gnu`
Using CPython 3.14.5
Creating virtual environment at: .venv
Activate with: source .venv/bin/activate
Resolved 13 packages in 275ms
Installed 13 packages in 31ms
 + annotated-types==0.8.0
 + cross-web==0.9.0
 + graphql-core==3.3.2
 + packaging==26.4
 + pydantic==2.14.4
 + pydantic-core==2.50.5
 + python-dateutil==4.0.0
 + sqlalchemy==2.1.9
 + sqlmodel==0.0.50
 + strawberry-graphql==0.341.3
 + typing-extensions==4.16.0
 + typing-inspection==0.4.5
 + tzdata==2026.6
warning: The package `strawberry-graphql==0.341.3` does not have an extra named `debug-server`
(server) guinaldoinacio@corbafo:~/praktikum/src/graphql/server$
(server) guinaldoinacio@corbafo:~/praktikum/src/graphql/server$ cat > graphql-server.py << 'EOF'
import typing
import strawberry
from sqlmodel import Field, Session, SQLModel, create_engine, select


@strawberry.type
class Sdm(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    npp: str
    nama: str


engine = create_engine("sqlite:///departemen-sdm.db")


def get_sdms():
    # SQLModel select statement
    with Session(engine) as session:
        statement = select(Sdm)
        results = session.exec(statement).all()
    return results


@strawberry.type
class Query:
    sdms: typing.List[Sdm] = strawberry.field(resolver=get_sdms)


schema = strawberry.Schema(query=Query)
EOF
(server) guinaldoinacio@corbafo:~/praktikum/src/graphql/server$ strawberry dev graphql-server
Traceback (most recent call last):
  File ".../strawberry/cli/__init__.py", line 2, in <module>
    from .app import app
  File ".../strawberry/cli/app.py", line 1, in <module>
    import typer
ModuleNotFoundError: No module named 'typer'

The above exception was the direct cause of the following exception:

strawberry.exceptions.missing_dependencies.MissingOptionalDependenciesError
(server) guinaldoinacio@corbafo:~/praktikum/src/graphql/server$ uv pip install "strawberry-graphql[cli,debug-server]"
Resolved 28 packages in 248ms
Installed 17 packages in 29ms
 + typer==0.29.3
 + uvicorn==0.55.0
 + starlette==1.10.0
 + (dan dependensi lain: click, rich, anyio, h11, websockets, dst.)
warning: The package `strawberry-graphql==0.341.3` does not have an extra named `debug-server`
(server) guinaldoinacio@corbafo:~/praktikum/src/graphql/server$ cat > requirements.txt << 'EOF'
strawberry-graphql[cli]
sqlmodel
EOF

uv pip install -r requirements.txt
Checked 2 packages in 1ms
(server) guinaldoinacio@corbafo:~/praktikum/src/graphql/server$ strawberry dev graphql-server
Running strawberry on http://0.0.0.0:8000/graphql 🍓
Cannot query field 'aktif' on type 'Sdm'.

GraphQL request:6:5
5 |     nama
6 |     aktif
  |     ^
7 |     gaji
Cannot query field 'gaji' on type 'Sdm'.
(server) guinaldoinacio@corbafo:~/praktikum/src/graphql/server$ sqlite3 departemen-sdm.db "
ALTER TABLE sdm ADD COLUMN aktif BOOLEAN NOT NULL DEFAULT 1;
ALTER TABLE sdm ADD COLUMN gaji FLOAT NOT NULL DEFAULT 0;
UPDATE sdm SET aktif = 1, gaji = 5500000.50 WHERE id = 1;
UPDATE sdm SET aktif = 0, gaji = 6250000.75 WHERE id = 2;
UPDATE sdm SET aktif = 1, gaji = 7100000.00 WHERE id = 3;
"
sqlite3 departemen-sdm.db ".schema sdm"
sqlite3 departemen-sdm.db "SELECT * FROM sdm;"
CREATE TABLE sdm (
  id INTEGER PRIMARY KEY,
  npp VARCHAR NOT NULL,
  nama VARCHAR NOT NULL
, aktif BOOLEAN NOT NULL DEFAULT 1, gaji FLOAT NOT NULL DEFAULT 0);
1|112233|Karyawan 1|1|5500000.5
2|223344|Karyawan 2|0|6250000.75
3|334455|Karyawan 3|1|7100000.0
(server) guinaldoinacio@corbafo:~/praktikum/src/graphql/server$ cat > graphql-server.py << 'EOF'
import typing
import strawberry
from sqlmodel import Field, Session, SQLModel, create_engine, select


@strawberry.type
class Sdm(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    npp: str
    nama: str
    aktif: bool
    gaji: float


engine = create_engine("sqlite:///departemen-sdm.db")


def get_sdms():
    # SQLModel select statement
    with Session(engine) as session:
        statement = select(Sdm)
        results = session.exec(statement).all()
    return results


@strawberry.type
class Query:
    sdms: typing.List[Sdm] = strawberry.field(resolver=get_sdms)


schema = strawberry.Schema(query=Query)
EOF
(server) guinaldoinacio@corbafo:~/praktikum/src/graphql/server$ strawberry dev graphql-server
Running strawberry on http://0.0.0.0:8000/graphql 🍓
```

> **Catatan:** log di atas masih memakai tabel sementara (`npp VARCHAR`, `gaji` 5500000.5 untuk id 1). Tabel ini kemudian diganti dengan salinan file asli pada Terminal 3. Bagian log yang panjang (instalasi paket, traceback) diringkas dengan tanda `...`.
---

<img width="1727" height="911" alt="image" src="https://github.com/user-attachments/assets/730718ca-0a2e-417d-addd-3f272fff14e4" />

**Pembahasan**:


---

## 4. Terminal 2: Client GraphQL dan Server gRPC

Isi: venv client GraphQL, `graphql-client.py`, venv server gRPC, `service.proto`, kompilasi, `server.py`, lalu pengujian client GraphQL dan gRPC setelah database dibangun ulang.

```text
guinaldoinacio@corbafo:~$ cd ~/praktikum/src/graphql/client
uv python pin cpython-3.14.5-linux-x86_64-gnu --managed-python
uv venv
source .venv/bin/activate

cat > requirements.txt << 'EOF'
gql[aiohttp]
EOF

uv pip install -r requirements.txt
Pinned `.python-version` to `cpython-3.14.5-linux-x86_64-gnu`
Using CPython 3.14.5
Creating virtual environment at: .venv
Resolved 14 packages in 224ms
Installed 14 packages in 12ms
 + aiohttp==3.14.5
 + gql==4.4.0
 + graphql-core==3.3.2
 + (dan dependensi lain)
(client) guinaldoinacio@corbafo:~/praktikum/src/graphql/client$ cat > graphql-client.py << 'EOF'
import asyncio

from gql import Client, gql
from gql.transport.aiohttp import AIOHTTPTransport


async def main():

    # Select your transport with a defined url endpoint
    transport = AIOHTTPTransport(url="http://localhost:8000/graphql")

    # Create a GraphQL client using the defined transport
    client = Client(transport=transport)

    # Provide a GraphQL query
    query = gql(
        """
        query getSdms {
          sdms {
            id
            npp
            nama
            aktif
            gaji
          }
        }
        """
    )

    # Using `async with` on the client will start a connection on the transport
    # and provide a `session` variable to execute queries on this connection
    async with client as session:

        # Execute the query
        result = await session.execute(query)
        print(result)


asyncio.run(main())
EOF

python graphql-client.py
{'sdms': [{'id': 1, 'npp': '112233', 'nama': 'Karyawan 1', 'aktif': True, 'gaji': 5500000.5}, {'id': 2, 'npp': '223344', 'nama': 'Karyawan 2', 'aktif': False, 'gaji': 6250000.75}, {'id': 3, 'npp': '334455', 'nama': 'Karyawan 3', 'aktif': True, 'gaji': 7100000.0}]}
(client) guinaldoinacio@corbafo:~/praktikum/src/graphql/client$ cd ~/praktikum/src/grpc/server
cp ~/praktikum/src/graphql/server/departemen-sdm.db .

uv python pin cpython-3.14.5-linux-x86_64-gnu --managed-python
uv venv
source .venv/bin/activate

cat > requirements.txt << 'EOF'
grpcio
grpcio-tools
sqlmodel
EOF

uv pip install -r requirements.txt
Pinned `.python-version` to `cpython-3.14.5-linux-x86_64-gnu`
Using CPython 3.14.5
Creating virtual environment at: .venv
Resolved 11 packages in 221ms
Installed 11 packages in 32ms
 + grpcio==1.85.4
 + grpcio-tools==1.85.4
 + protobuf==7.36.2
 + sqlmodel==0.0.50
 + (dan dependensi lain)
(server) guinaldoinacio@corbafo:~/praktikum/src/grpc/server$ cat > service.proto << 'EOF'
syntax = "proto3";

package mydb;

message SdmRequest {
  int32 id = 1;
}

message SdmResponse {
  int32 id = 1;
  string npp = 2;
  string nama = 3;
  bool aktif = 4;
  double gaji = 5;
}

service SdmService {
  rpc GetSdm (SdmRequest) returns (SdmResponse);
}
EOF

python -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. service.proto
ls -la service_pb2*
-rw-r--r-- 1 guinaldoinacio guinaldoinacio 1721 Nov 29 03:21 service_pb2.py
-rw-r--r-- 1 guinaldoinacio guinaldoinacio 3315 Nov 29 03:21 service_pb2_grpc.py
(server) guinaldoinacio@corbafo:~/praktikum/src/grpc/server$ cat > server.py << 'EOF'
import grpc
from concurrent import futures
from sqlmodel import Field, Session, SQLModel, create_engine, select

# Import generated stubs
import service_pb2
import service_pb2_grpc


class Sdm(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    npp: str
    nama: str
    aktif: bool
    gaji: float


engine = create_engine("sqlite:///departemen-sdm.db")


class SdmServiceServicer(service_pb2_grpc.SdmServiceServicer):
    def GetSdm(self, request, context):
        with Session(engine) as session:
            statement = select(Sdm).where(Sdm.id == request.id)
            results = session.exec(statement)
            sdm_result = results.first()
            if sdm_result is None:
                context.set_code(grpc.StatusCode.NOT_FOUND)
                context.set_details("User not found")
                return service_pb2.SdmResponse()

            return service_pb2.SdmResponse(
                id=sdm_result.id,
                npp=sdm_result.npp,
                nama=sdm_result.nama,
                aktif=sdm_result.aktif,
                gaji=sdm_result.gaji,
            )


def serve():
    # Initialize the server
    server = grpc.server(futures.ThreadPoolExecutor(max_workers=10))
    service_pb2_grpc.add_SdmServiceServicer_to_server(SdmServiceServicer(), server)

    # Listen on port 50051
    server.add_insecure_port('[::]:50051')
    print("Server started. Listening on port 50051...")

    server.start()
    server.wait_for_termination()


if __name__ == '__main__':
    serve()
EOF

python server.py
Server started. Listening on port 50051...
^CTraceback (most recent call last):
  ...
KeyboardInterrupt

(server) guinaldoinacio@corbafo:~/praktikum/src/grpc/server$ cd ~/praktikum/src/graphql/client && source .venv/bin/activate
python graphql-client.py
{'sdms': [{'id': 1, 'npp': '112233', 'nama': 'Karyawan 1', 'aktif': True, 'gaji': 5250000.5}, {'id': 2, 'npp': '223344', 'nama': 'Karyawan 2', 'aktif': False, 'gaji': 5500001.0}, {'id': 3, 'npp': '334455', 'nama': 'Karyawan 3', 'aktif': True, 'gaji': 5750001.5}]}
(client) guinaldoinacio@corbafo:~/praktikum/src/graphql/client$ cd ~/praktikum/src/grpc/client && source .venv/bin/activate && python client.py
ID    : 1
NPP   : 112233
Nama  : Karyawan 1
Aktif : True
Gaji  : 5250000.5
Error: StatusCode.NOT_FOUND - User not found
(client) guinaldoinacio@corbafo:~/praktikum/src/grpc/client$ # terminal 2
cd ~/praktikum/src/graphql/client && source .venv/bin/activate
python graphql-client.py
{'sdms': [{'id': 1, 'npp': '112233', 'nama': 'Karyawan 1', 'aktif': True, 'gaji': 5250000.5}, {'id': 2, 'npp': '223344', 'nama': 'Karyawan 2', 'aktif': False, 'gaji': 5500001.0}, {'id': 3, 'npp': '334455', 'nama': 'Karyawan 3', 'aktif': True, 'gaji': 5750001.5}]}
```

> **Catatan:** output `graphql-client.py` pertama (`gaji` 5500000.5) berasal dari tabel sementara. Output setelah database dibangun ulang dari file asli (`gaji` 5250000.5 untuk id 1) adalah hasil yang valid. Traceback `KeyboardInterrupt` muncul karena server dihentikan dengan `Ctrl+C` dan diringkas dengan `...`.

---

## 5. Terminal 3: Client gRPC dan Pembangunan Ulang Database

Isi: venv client gRPC, kompilasi proto di sisi client, `client.py`, pencarian file database asli, pengecekan skema, dan pembangunan ulang database dari file asli (`modul08`).

```text
guinaldoinacio@corbafo:~$ cd ~/praktikum/src/grpc/client
uv python pin cpython-3.14.5-linux-x86_64-gnu --managed-python
uv venv
source .venv/bin/activate

cat > requirements.txt << 'EOF'
grpcio
grpcio-tools
EOF

uv pip install -r requirements.txt

# proto harus SAMA dengan milik server
cp ../server/service.proto .
python -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. service.proto
Pinned `.python-version` to `cpython-3.14.5-linux-x86_64-gnu`
Using CPython 3.14.5
Creating virtual environment at: .venv
Resolved 5 packages in 7ms
Installed 5 packages in 11ms
 + grpcio==1.85.4
 + grpcio-tools==1.85.4
 + protobuf==7.36.2
 + setuptools==84.2.1
 + typing-extensions==4.16.0
(client) guinaldoinacio@corbafo:~/praktikum/src/grpc/client$ cat > client.py << 'EOF'
import grpc
import service_pb2
import service_pb2_grpc


def run_client():
    # Create a connection (channel) to the server
    with grpc.insecure_channel('localhost:50051') as channel:
        # Create a stub (the client)
        stub = service_pb2_grpc.SdmServiceStub(channel)

        # Request dengan id yang ada
        request = service_pb2.SdmRequest(id=1)

        try:
            response = stub.GetSdm(request)
            print(f"ID    : {response.id}")
            print(f"NPP   : {response.npp}")
            print(f"Nama  : {response.nama}")
            print(f"Aktif : {response.aktif}")
            print(f"Gaji  : {response.gaji}")
        except grpc.RpcError as e:
            print(f"Error: {e.code()} - {e.details()}")

        # Request dengan id yang tidak ada
        request_not_found = service_pb2.SdmRequest(id=10000)

        try:
            response = stub.GetSdm(request_not_found)
            print(f"Nama: {response.nama}")
        except grpc.RpcError as e:
            print(f"Error: {e.code()} - {e.details()}")


if __name__ == '__main__':
    run_client()
EOF

python client.py
ID    : 1
NPP   : 112233
Nama  : Karyawan 1
Aktif : True
Gaji  : 5500000.5
Error: StatusCode.NOT_FOUND - User not found
(client) guinaldoinacio@corbafo:~/praktikum/src/grpc/client$ sqlite3 /path/ke/file-aslimu.db ".schema"
Error: unable to open database "/path/ke/file-aslimu.db": unable to open database file
(client) guinaldoinacio@corbafo:~/praktikum/src/grpc/client$ find ~ -name "*.db" 2>/dev/null
/home/guinaldoinacio/modul08/src/departemen-sdm.db
/home/guinaldoinacio/praktikum/src/graphql/server/departemen-sdm.db
/home/guinaldoinacio/praktikum/src/grpc/server/departemen-sdm.db
(client) guinaldoinacio@corbafo:~/praktikum/src/grpc/client$ sqlite3 /home/guinaldoinacio/modul08/src/departemen-sdm.db ".schema"
sqlite3 /home/guinaldoinacio/modul08/src/departemen-sdm.db ".tables"
CREATE TABLE sdm (id INTEGER PRIMARY KEY, npp CHAR(6), nama VARCHAR(50));
sdm
(client) guinaldoinacio@corbafo:~/praktikum/src/grpc/client$ sqlite3 -header -column /home/guinaldoinacio/modul08/src/departemen-sdm.db "SELECT * FROM sdm;"
id  npp     nama
--  ------  ----------
1   112233  Karyawan 1
2   223344  Karyawan 2
3   334455  Karyawan 3
(client) guinaldoinacio@corbafo:~/praktikum/src/grpc/client$ cp /home/guinaldoinacio/modul08/src/departemen-sdm.db ~/praktikum/src/graphql/server/departemen-sdm.db
cd ~/praktikum/src/graphql/server

sqlite3 departemen-sdm.db "
ALTER TABLE sdm ADD COLUMN aktif BOOLEAN NOT NULL DEFAULT 1;
ALTER TABLE sdm ADD COLUMN gaji FLOAT NOT NULL DEFAULT 0;
UPDATE sdm SET aktif = CASE WHEN id % 2 = 1 THEN 1 ELSE 0 END,
               gaji  = 5000000.0 + (id * 250000.5);
"

sqlite3 departemen-sdm.db ".schema"
sqlite3 -header -column departemen-sdm.db "SELECT * FROM sdm;"

cp departemen-sdm.db ~/praktikum/src/grpc/server/departemen-sdm.db
CREATE TABLE sdm (id INTEGER PRIMARY KEY, npp CHAR(6), nama VARCHAR(50), aktif BOOLEAN NOT NULL DEFAULT 1, gaji FLOAT NOT NULL DEFAULT 0);
id  npp     nama        aktif  gaji
--  ------  ----------  -----  ---------
1   112233  Karyawan 1  1      5250000.5
2   223344  Karyawan 2  0      5500001.0
3   334455  Karyawan 3  1      5750001.5
(client) guinaldoinacio@corbafo:~/praktikum/src/graphql/server$
```

> **Catatan:** `Gaji : 5500000.5` pada eksekusi `client.py` pertama berasal dari tabel sementara. Setelah database dibangun ulang dari file asli, nilai id 1 menjadi `5250000.5` (lihat Terminal 2). Perintah `sqlite3 /path/ke/...` gagal karena hanya contoh penulisan path, lalu diganti dengan lokasi sebenarnya hasil `find`.

---

## 6. Kendala dan Solusi

| Kendala | Penyebab | Solusi |
|---|---|---|
| `ModuleNotFoundError: No module named 'typer'` | CLI Strawberry membutuhkan extra `cli` | `uv pip install "strawberry-graphql[cli]"` |
| `Cannot query field 'aktif' on type 'Sdm'` | Model dan tabel belum punya kolom `aktif` dan `gaji` | Tambah kolom ke tabel dan model, lalu restart server |
| `unable to open database file` | Path contoh (`/path/ke/file-aslimu.db`) tidak ada | Cari file dengan `find ~ -name "*.db"` |
| Tabel asli belum memuat BOOLEAN dan FLOAT | Tabel asli hanya `id`, `npp`, `nama` | Tambah `aktif` dan `gaji` pada **salinan** database |
| `user_pb2` pada contoh modul | Salah nama modul pada blok `NOT_FOUND` | Diganti menjadi `service_pb2` |

## 7. Hasil Akhir

**GraphQL (client mengambil semua data):**

```text
{'sdms': [{'id': 1, 'npp': '112233', 'nama': 'Karyawan 1', 'aktif': True, 'gaji': 5250000.5},
          {'id': 2, 'npp': '223344', 'nama': 'Karyawan 2', 'aktif': False, 'gaji': 5500001.0},
          {'id': 3, 'npp': '334455', 'nama': 'Karyawan 3', 'aktif': True, 'gaji': 5750001.5}]}
```

**gRPC (client mengambil satu data dan menguji data yang tidak ada):**

```text
ID    : 1
NPP   : 112233
Nama  : Karyawan 1
Aktif : True
Gaji  : 5250000.5
Error: StatusCode.NOT_FOUND - User not found
```

## 8. Kesimpulan

1. Server GraphQL (Strawberry + SQLModel) dan klien `gql` berhasil mengambil seluruh data tabel `sdm`.
2. File `service.proto` berhasil dikompilasi, dan server serta klien gRPC berhasil mengambil satu data berdasarkan `id`, termasuk penanganan `NOT_FOUND`.
3. Tabel `sdm` memuat tipe INT (`id`), CHAR (`npp`), VARCHAR (`nama`), BOOLEAN (`aktif`), dan FLOAT (`gaji`), sehingga memenuhi syarat tugas.
4. GraphQL memberi fleksibilitas pada klien untuk memilih field, sedangkan gRPC memberi kontrak yang ketat melalui `service.proto` dengan serialisasi Protocol Buffers.
5. Tipe `FLOAT` pada SQLite dipetakan ke `float` di Python dan `double` di Protocol Buffers agar presisi 64-bit terjaga.

## Lampiran: Bukti Tambahan yang Perlu Dilampirkan

<img width="1366" height="869" alt="Screenshot 2026-11-29 035759" src="https://github.com/user-attachments/assets/6e4ed520-2471-4f33-bf73-09c4f40dc087" />
<img width="1368" height="876" alt="image" src="https://github.com/user-attachments/assets/0da5dfec-f30e-4afd-a95f-5c4b0f224334" />


