# Build seguro local do RTK (Rust Token Killer) — fork orseni/rtk

## Contexto
- Upstream: `rtk-ai/rtk` (Apache-2.0, Rust, 58k★). Fork criado: `github.com/orseni/rtk`.
- Branch de trabalho: `secure-local-build` (sem commits sem autorização).
- Objetivo: versão **segura, sem acesso remoto, sem atualizações remotas**, instalada globalmente estilo brew.

## Auditoria de segurança (4 subagentes) — VEREDITO: liberado p/ build
- [x] Egress de rede: único cliente HTTP (`ureq`) só na telemetria; endpoint via `option_env!` (compile-time). Build do fonte sem a var = zero rede (comprovado).
- [x] Auto-update/version-check: **não existe** no binário.
- [x] `local_llm`: benigno (params de download ignorados; só regex).
- [x] Execução de comando: segura (argv arrays; `sh -c` só em modos explícitos do usuário).
- [x] Supply chain: limpa (203 crates de crates.io c/ checksum; `ureq` usa rustls; `build.rs` benigno).
- [x] Achado LOCAL (não-remoto): args de comando completos gravados em SQLite + tee `*.log` com perm 0644 (world-readable) — pode conter `psql ...user:pass`, `curl -H Authorization`. Nada sai da máquina.

## Mudanças para a "versão segura" (mínimas, focadas)
- [ ] **Neutralizar rede (garantia verificável de "sem acesso remoto")**
  - [ ] `src/core/telemetry.rs`: `TELEMETRY_URL = None` fixo; remover `TELEMETRY_TOKEN`; remover transporte `ureq` de `send_ping`.
  - [ ] `src/core/telemetry_cmd.rs`: remover `send_erasure_request` (contato remoto) e seu uso em `run_forget` (purge local permanece).
  - [ ] `Cargo.toml`: remover dependência `ureq` → binário sem cliente HTTP linkado.
- [ ] **Hardening credenciais em repouso (0600)** — responde ao "vazamento de credenciais" pedido
  - [ ] `src/core/tracking.rs`: chmod 0600 no DB (+ `-wal`/`-shm`) após abrir (cfg unix).
  - [ ] `src/core/tee.rs`: chmod 0600 nos arquivos `tee/*.log` após escrever (cfg unix).

## Verificação (provar que funciona)
- [ ] `cargo build --release` sem `RTK_TELEMETRY_URL` → build limpo sob `-D warnings`.
- [ ] `cargo test` (núcleo) passa.
- [ ] Confirmar ausência de `ureq`/símbolos TLS no binário.
- [ ] `rtk --version` e `rtk gain` funcionam.

## Instalação global (estilo brew)
- [ ] Copiar binário release p/ `/opt/homebrew/bin/rtk` (no PATH, sem sudo), chmod 755.
- [ ] Verificar `which rtk` + execução de qualquer diretório.

## Revisão (concluído)
- **Fork:** `github.com/orseni/rtk` criado (conta `orseni`). Clone local em `~/Desenvolvimento/rtk`, branch `secure-local-build` (SEM commit — aguardando autorização).
- **Auditoria:** sem código malicioso, sem backdoor, sem phone-home ativo, sem auto-update, supply chain limpa. Único achado material = vazamento LOCAL (args de comando em DB/tee 0644) — corrigido.
- **Rede neutralizada (verificável):** `ureq` removido (-388 linhas no Cargo.lock); `cargo tree` não tem nenhum cliente HTTP/TLS/async; `otool -L` só mostra libiconv/CoreFoundation/libSystem. `TELEMETRY_URL=None` fixo. Impossível egress autônomo.
- **Hardening 0600:** DB (`history.db`+wal+shm), tee `*.log` (novos via código + existentes via chmod). Dir tee 0700.
- **Build:** `cargo build --release --target aarch64-apple-darwin` (arm64 nativo, igual ao brew). 2005 testes passando, build limpo sob `-D warnings`.
- **Instalado:** `/opt/homebrew/bin/rtk` (arm64, 6.1M, no PATH, sem sudo). `rtk --version` = 0.40.0, `rtk gain`/filtros funcionando globalmente.
- **Sem atualização remota:** não existe mecanismo de auto-update no binário; instalação manual do fonte → nada liga o binário a releases remotos.

### Como atualizar no futuro (manual, sem rede automática)
```bash
cd ~/Desenvolvimento/rtk && git fetch upstream && git rebase upstream/develop secure-local-build
cargo build --release --target aarch64-apple-darwin
cp target/aarch64-apple-darwin/release/rtk /opt/homebrew/bin/rtk
```

### Reverter instalação
```bash
rm /opt/homebrew/bin/rtk
```
