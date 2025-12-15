# Ambiente de teste com Vagrant + VirtualBox

Este repositório cria uma VM Ubuntu focal (20.04) com Nginx exposto em `http://localhost:8080` para validar rapidamente sua instalação do Vagrant e VirtualBox.

## Pré-requisitos
- Vagrant instalado e no PATH
- Oracle VirtualBox instalado
- Docker e Docker Compose instalados
- (Opcional) `curl` no host para testar via terminal

## Como subir o ambiente
1. Abra um terminal na pasta do projeto `vagrant-test`.
2. Inicialize e provisiona a VM:
   ```powershell
   vagrant up
   ```
   - O provisionamento instala Nginx e publica uma página simples.
3. Verifique o status:
   ```powershell
   vagrant status
   ```
4. (Opcional) Acesse a VM por SSH:
   ```powershell
   vagrant ssh
   ```

## Rotina de teste com Docker + Docker Compose
1. Ainda na pasta `vagrant-test`, suba o serviço Nginx via Compose:
  ```powershell
  docker compose up -d
  ```
  - Publica `http://localhost:8081` com uma página de teste simples.
  - Inclui healthcheck interno (wget) para sinalizar readiness.
2. Validar no navegador acessando `http://localhost:8081` ou via terminal:
  ```powershell
  curl http://localhost:8081
  ```
3. Parar e remover os containers criados por este teste:
  ```powershell
  docker compose down
  ```

## Como testar
- Navegador: abra `http://localhost:8080` e confirme a mensagem "Vagrant test OK".
- Terminal (no host):
  ```powershell
  curl http://localhost:8080
  ```

## Parar ou destruir
- Suspender/pausar sem perder estado:
  ```powershell
  vagrant halt
  ```
- Remover a VM e todo o provisionamento (libera espaço):
  ```powershell
  vagrant destroy -f
  ```

## Notas rápidas
- A porta 8080 no host é mapeada para a porta 80 da VM (auto-correct ativa caso 8080 esteja em uso).
- O arquivo de índice editado pelo provisionamento é `/var/www/html/index.nginx-debian.html`.
- Para reprovisionar após ajustes no `Vagrantfile`:
  ```powershell
  vagrant reload --provision
  ```
- A rotina Docker mapeia `./docker/index.html` para `/usr/share/nginx/html/index.html` e expõe `localhost:8081 -> 80/tcp` no container.
