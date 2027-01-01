# Termicode

Terminal com interface gráfica que explica os comandos, em português ou inglês.

## Baixar a versão 1.6.0
- **Windows 10 e 11:** [Termicode-1.6.0-instalador.exe](https://github.com/valdickrodrigues07-prog/termicode/releases/download/v1.6.0/Termicode-1.6.0-instalador.exe)
- **Linux (64 bits, Ubuntu 22.04 ou mais novo):** [Termicode-1.6.0-linux-x64.tar.gz](https://github.com/valdickrodrigues07-prog/termicode/releases/download/v1.6.0/Termicode-1.6.0-linux-x64.tar.gz)
- **Android 8 ou mais novo:** [Termicode-1.6.0-android.apk](https://github.com/valdickrodrigues07-prog/termicode/releases/download/v1.6.0/Termicode-1.6.0-android.apk) (**em desenvolvimento**)

## Novidades
- Barra de pesquisa no topo: acha pastas e arquivos da Área de Trabalho ou do computador todo.
- Primeira versão para Linux.

## Instalar
**Windows:** abra o arquivo. Não pede administrador. O instalador não tem assinatura digital, então o Windows pode mostrar um aviso.

**Linux:** não precisa instalar. Extraia e abra:
```
tar -xzf Termicode-1.6.0-linux-x64.tar.gz
./Termicode/termicode
```
Se a janela não abrir, instale o que costuma faltar: `sudo apt install libxcb-cursor0 libnss3 libegl1`.
Foi testado de forma automática no Ubuntu 22.04; outras distribuições ainda não foram testadas.
A janela usa o Qt pelo PySide6 (licença LGPL v3), em arquivos separados na pasta `_internal`.

**Android:** o app ainda está em desenvolvimento e pode ter falhas. Abra o APK no telefone e permita instalar por esse aplicativo quando o Android perguntar. O app explica comandos, tem receitas e guarda trechos de código. Funciona sem internet e não pede permissões.
