# Meu Controlo Yango — Android

Este projecto gera um APK Android através do GitHub Actions, sem precisar de computador.

## Como gerar o APK pelo telefone
1. Crie uma conta em https://github.com/ e inicie sessão.
2. Crie um repositório novo chamado `meu-controlo-yango` (público ou privado).
3. Envie todos os ficheiros e pastas deste ZIP para a raiz do repositório, mantendo a estrutura.
4. Abra o separador **Actions**, escolha **Build APK** e toque em **Run workflow** (ou aguarde o build automático depois do envio).
5. Quando terminar, abra a execução concluída, desça até **Artifacts** e descarregue `meu-controlo-yango-apk`.
6. Extraia o ZIP do artefacto e instale `app-debug.apk` no Android. Poderá ser necessário autorizar instalação desta origem.

Os dados ficam guardados localmente no telefone. Não desinstale/limpe os dados da aplicação se quiser preservar os registos.
