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

## 8. Pembahasan

8.1 Lingkungan kerja
Praktikum dikerjakan di Ubuntu dengan uv sebagai pengelola Python dan paket. Setiap komponen (graphql/server, graphql/client, grpc/server, grpc/client) memiliki virtual environment sendiri dengan requirements.txt sendiri. Pemisahan ini mencerminkan prinsip microservices: tiap layanan berdiri sendiri dan dependensinya tidak saling mengganggu. Konsekuensinya, venv aktif harus selalu sesuai direktori kerja dan dinonaktifkan dengan deactivate sebelum pindah direktori.
Seluruh file dibuat dengan heredoc (cat > file << 'EOF'), sehingga tidak membutuhkan editor teks seperti nano.

8.2 Basis data dan pemetaan tipe data

Tabel asli sdm hanya memiliki id, npp, dan nama. Karena tugas mensyaratkan tipe BOOLEAN dan FLOAT, dua kolom ditambahkan pada salinan database (aktif dan gaji), sedangkan file asli di modul08 tidak diubah. Nilai aktif dan gaji pada salinan adalah data contoh yang diisi lewat UPDATE, bukan data asli.

Tipe data kolom dipetakan ke tiap lapisan sebagai berikut:

Kolom	Tipe SQLite	Python (SQLModel)	GraphQL	Protocol Buffers
id	INTEGER (primary key)	int | None	Int	int32
npp	CHAR(6)	str	String	string
nama	VARCHAR(50)	str	String	string
aktif	BOOLEAN	bool	Boolean	bool
gaji	FLOAT	float	Float	double

Beberapa catatan terkait SQLite:

SQLite memakai type affinity, sehingga CHAR(6) dan VARCHAR(50) sama-sama bersifat teks dan panjangnya tidak dibatasi secara ketat. Perbedaan CHAR dan VARCHAR tetap tercatat pada skema, sehingga syarat tipe data pada tugas terpenuhi.
BOOLEAN disimpan sebagai bilangan bulat 0 atau 1. Pada output SQLite terlihat 1 dan 0, tetapi setelah melewati SQLModel nilainya menjadi True dan False.
FLOAT disimpan sebagai bilangan real 64-bit. Karena itu pada Protocol Buffers dipilih double, bukan float yang hanya 32-bit, agar nilai seperti 5250000.5 tidak kehilangan presisi.

8.3 GraphQL

Server GraphQL terdiri dari tiga bagian: kelas model Sdm, resolver get_sdms yang menjalankan select(Sdm) ke SQLite, dan kelas Query dengan field sdms yang menghasilkan daftar Sdm. Seluruh akses dilayani melalui satu endpoint, yaitu http://localhost:8000/graphql.

Hal yang teramati selama praktikum:

Server hanya mengenal field yang didefinisikan pada model. Ketika klien meminta aktif dan gaji sebelum model diperbarui, server menolak dengan pesan Cannot query field 'aktif' on type 'Sdm'. Ini menunjukkan bahwa GraphQL bersifat strongly typed: skema adalah kontrak antara klien dan server.
Klien menentukan sendiri field yang dikembalikan. Query yang meminta id npp nama hanya menghasilkan tiga field itu, dan setelah aktif serta gaji ditambahkan ke query, keduanya ikut dikembalikan. Dengan begitu klien tidak menerima data berlebih (over-fetching).
Klien gql bekerja secara asinkron (asyncio) melalui AIOHTTPTransport, lalu mengeksekusi query dengan session.execute(query).
Resolver get_sdms tidak memiliki argumen, sehingga hanya mendukung "ambil semua data", sesuai kebutuhan Tugas 1. Untuk mengambil satu data, resolver perlu diberi argumen seperti id.

8.4 gRPC

Alur kerja gRPC dimulai dari file kontrak service.proto, yang mendefinisikan pesan SdmRequest (berisi id), pesan SdmResponse (berisi id, npp, nama, aktif, gaji), dan layanan SdmService dengan satu RPC GetSdm. File ini dikompilasi dengan grpc_tools.protoc menjadi service_pb2.py (kelas pesan) dan service_pb2_grpc.py (stub klien dan servicer server). Kedua file hasil kompilasi tidak diedit langsung, dan service.proto yang dikompilasi di server dan klien harus identik. Karena itu file proto disalin dari server ke klien dengan cp ../server/service.proto . sebelum dikompilasi.

Hal yang teramati selama praktikum:

Server memakai ThreadPoolExecutor dengan 10 worker dan mendengarkan pada port 50051. Method GetSdm mengambil satu baris berdasarkan id.
Untuk id yang tidak ada (10000), server mengatur grpc.StatusCode.NOT_FOUND dan detail User not found. Klien menangkapnya sebagai grpc.RpcError, sehingga penanganan galat berjalan melalui status code, bukan lewat isi respons.
Pada contoh di modul, blok NOT_FOUND memakai user_pb2.SdmResponse(). Nama modul itu tidak ada, sehingga akan menimbulkan NameError. Pada praktikum ini diganti menjadi service_pb2.SdmResponse().
Server memakai add_insecure_port, yang berarti komunikasi tanpa enkripsi. Ini memadai untuk praktikum di mesin lokal, tetapi untuk produksi diperlukan TLS.
Karena Tugas 2 hanya meminta satu data per request, respons cukup berupa satu pesan. Untuk mengembalikan seluruh data diperlukan pesan dengan repeated, seperti dijelaskan pada modul.

8.5 Perbandingan GraphQL dan gRPC

Kedua layanan membaca tabel yang sama dan menghasilkan data yang konsisten (gaji id 1 bernilai 5250000.5 pada keduanya), tetapi cara kerjanya berbeda:

Aspek	GraphQL	gRPC
Kontrak	Skema (kelas Sdm, Query)	File service.proto
Format data	JSON melalui HTTP	Protocol Buffers (biner)
Cara klien meminta data	Menulis query dan memilih field	Memanggil method GetSdm pada stub
Titik akses	Satu endpoint /graphql	Satu method per RPC pada port 50051
Langkah tambahan	Tidak ada kompilasi	Kompilasi .proto di server dan klien
Penanganan galat	Pesan galat pada respons	Status code (NOT_FOUND)
Pengujian interaktif	GraphQL Explorer di browser	Perlu klien (script)
Cocok untuk	API ke frontend dengan kebutuhan data beragam	Komunikasi antar-service internal

Pada praktikum ini GraphQL dipakai untuk mengambil semua data dan gRPC untuk mengambil satu data, sesuai pembagian tugas. Keduanya dapat melayani kedua kebutuhan: GraphQL dengan menambahkan argumen pada resolver, dan gRPC dengan menambahkan pesan repeated.

8.6 Kendala dan analisis
typer tidak ditemukan. Perintah strawberry dev membutuhkan extra cli. Solusinya memasang strawberry-graphql[cli]. Peringatan does not have an extra named debug-server pada log muncul karena extra tersebut tidak ada pada Strawberry versi 0.341.3, sehingga tidak berbahaya dan dihapus dari requirements.txt.
Query gagal karena field belum ada. Kolom aktif dan gaji harus ada di tiga tempat sekaligus: tabel SQLite, model Python, dan (untuk gRPC) service.proto. Bila salah satunya tertinggal, query atau pemanggilan gagal.
Tabel sementara dan tabel asli. Pada awalnya dipakai tabel buatan sendiri karena file asli belum ditemukan di Ubuntu. Setelah file asli ditemukan lewat find dan skemanya dicek (npp CHAR(6), nama VARCHAR(50)), database dibangun ulang dari salinan file asli sehingga tipe CHAR terpenuhi secara alami. Karena itu output yang memakai tabel sementara (gaji 5500000.5) tidak dipakai sebagai hasil akhir.
Server harus dijalankan sebelum klien, masing-masing pada terminal terpisah. Setelah database diganti, server perlu di-restart agar membaca data terbaru.

8.7 Keterbatasan
Nilai aktif dan gaji adalah data contoh yang dibuat untuk memenuhi syarat tipe data, bukan data kepegawaian sebenarnya.
Resolver GraphQL belum mendukung filter atau pencarian, dan RPC gRPC hanya mengambil satu data.
Koneksi gRPC tidak terenkripsi, dan kedua server tidak memiliki autentikasi.
Tidak ada operasi tulis (tambah, ubah, hapus). Praktikum hanya mencakup operasi baca.

## 9. Kesimpulan

1. Server GraphQL (Strawberry + SQLModel) dan klien `gql` berhasil mengambil seluruh data tabel `sdm`.
2. File `service.proto` berhasil dikompilasi, dan server serta klien gRPC berhasil mengambil satu data berdasarkan `id`, termasuk penanganan `NOT_FOUND`.
3. Tabel `sdm` memuat tipe INT (`id`), CHAR (`npp`), VARCHAR (`nama`), BOOLEAN (`aktif`), dan FLOAT (`gaji`), sehingga memenuhi syarat tugas.
4. GraphQL memberi fleksibilitas pada klien untuk memilih field, sedangkan gRPC memberi kontrak yang ketat melalui `service.proto` dengan serialisasi Protocol Buffers.
5. Tipe `FLOAT` pada SQLite dipetakan ke `float` di Python dan `double` di Protocol Buffers agar presisi 64-bit terjaga.

## Lampiran: Bukti Tambahan yang Perlu Dilampirkan

Terminal 1: Persiapan dan Server GraphQL

<img width="1727" height="911" alt="image" src="https://github.com/user-attachments/assets/730718ca-0a2e-417d-addd-3f272fff14e4" />
<img width="1520" height="911" alt="image" src="https://github.com/user-attachments/assets/4187efd1-a90c-4b3d-ab40-fb1af1448133" />
<img width="1447" height="878" alt="image" src="https://github.com/user-attachments/assets/12aab4ad-4388-45af-8c8b-33d7f61b66da" />
<img width="1405" height="894" alt="image" src="https://github.com/user-attachments/assets/1c255447-9690-4160-a7a6-6c580e2b0885" />
<img width="1886" height="568" alt="image" src="https://github.com/user-attachments/assets/9c1aae15-4adf-41f3-8f2b-740e25d184b5" />
<img width="1473" height="845" alt="image" src="https://github.com/user-attachments/assets/45a3ec38-2ce6-4bc9-84fd-5f99eaa0768b" />
<img width="1876" height="890" alt="image" src="https://github.com/user-attachments/assets/2ef0b7e3-049e-4822-8ef9-8f7e447dabf8" />
<img width="1503" height="892" alt="image" src="https://github.com/user-attachments/assets/8db95ffb-2966-4d53-9bf4-23f5ee434b6b" />
<img width="992" height="810" alt="image" src="https://github.com/user-attachments/assets/02c1328b-abeb-403a-abcf-df227ea5d414" />
<img width="1895" height="274" alt="image" src="https://github.com/user-attachments/assets/272a3933-cdc3-40cd-99b3-c91a763eff11" />

Terminal 2: Client GraphQL dan Server gRPC

<img width="890" height="808" alt="image" src="https://github.com/user-attachments/assets/b1e6086d-152d-4302-9d93-f81dc0b72451" />
<img width="1358" height="894" alt="image" src="https://github.com/user-attachments/assets/0ef049f1-7214-43bf-8b87-c753c32d3f43" />
<img width="1916" height="178" alt="image" src="https://github.com/user-attachments/assets/347a7d5a-34e9-4943-a79a-745442b2105d" />
<img width="1335" height="841" alt="image" src="https://github.com/user-attachments/assets/4b3448a6-745d-4fe9-a1b9-5c566a9b87bf" />
<img width="1258" height="712" alt="image" src="https://github.com/user-attachments/assets/bd2b8b11-46b4-420c-be18-8ed91acc2cc8" />
<img width="945" height="871" alt="image" src="https://github.com/user-attachments/assets/4d0d9e15-be12-4a5f-b95b-41e3f54a4440" />
<img width="1580" height="673" alt="image" src="https://github.com/user-attachments/assets/d3732b0f-bf3d-4dbf-afc3-a6c87fc09222" />
<img width="1585" height="693" alt="image" src="https://github.com/user-attachments/assets/f92a0094-9a07-49c4-873f-49e5c13b3fe6" />
<img width="1890" height="357" alt="image" src="https://github.com/user-attachments/assets/5db47dc9-2314-4cb3-8e8e-daa54804b0bc" />

Terminal 3: Client gRPC dan Pembangunan Ulang Database

<img width="901" height="572" alt="image" src="https://github.com/user-attachments/assets/642d5005-c97c-4690-8a58-ddf5747ac9c4" />
<img width="943" height="911" alt="image" src="https://github.com/user-attachments/assets/ac9f5f3b-3ec7-456c-b50e-a19f62142cae" />
<img width="1877" height="537" alt="image" src="https://github.com/user-attachments/assets/2636788f-1b01-44d8-93eb-d4a8a7bf954f" />
<img width="1876" height="875" alt="image" src="https://github.com/user-attachments/assets/5e9a5886-1293-4612-9b85-83f0cdd2c052" /
<img width="1366" height="869" alt="Screenshot 2026-11-29 035759" src="https://github.com/user-attachments/assets/6e4ed520-2471-4f33-bf73-09c4f40dc087" />
<img width="1366" height="869" alt="Screenshot 2026-11-29 035759" src="https://github.com/user-attachments/assets/23838ffd-8b34-47f2-9e42-22383632cc00" />
<img width="1368" height="876" alt="image" src="https://github.com/user-attachments/assets/0da5dfec-f30e-4afd-a95f-5c4b0f224334" />


