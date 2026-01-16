# rauthy v0.33.4

# Requirements
* Node 24+
* Visual Studio 2022
* Rust 1.8+?
* PostgreSQL


```
set DATABASE_URL=postgresql://<USER>:<PW>@localhost:5412/rauthybuild
dropdb.exe -p 5412 -U postgres -w rauthybuild
createdb.exe -p 5412 -O rauthy -U postgres -w rauthybuild

#2026 aws lc sys C11 error https://github.com/aws/aws-lc-rs/issues/961
set AWS_LC_SYS_CFLAGS=-std:c11 -experimental:c11atomics

# IMPORTANT: Start a Visual Studio Developer Command Propmt 2022, NOT 2026 
# (if started wrong, delete all aws-lc-sys from target\release\build)

cargo install wasm-pack mdbook mdbook-admonish

cd src/wasm-modules
#rm -rf ../../frontend/src/wasm/*

wasm-pack build -d ../../frontend/src/wasm/spow --no-pack --out-name spow --features spow
wasm-pack build -d ../../frontend/src/wasm/md --no-pack --out-name md --features md
cd ..\..

cd frontend
npm install 
npm run build
cd ..

cargo build --release
```
