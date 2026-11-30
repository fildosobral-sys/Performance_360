# Performance Individual 360

Aplicativo de avaliação individual com checklist de ocorrências, histórico, relatório individual, PDI e arte para compartilhamento. O piloto começa pela **Loja 28**.

## Rodar localmente

Com Python 3 instalado, execute o comando na raiz do repositório.

```sh
python -m http.server 8080 --bind 127.0.0.1
```

Abra [http://localhost:8080](http://localhost:8080). Em uma base nova, a filial inicial é **Loja 28**. O seletor **Filial** no cabeçalho permite abrir, cadastrar e renomear filiais. Cada filial tem sua própria equipe, avaliações e evidências.

## Armazenamento e backup

- Os dados ficam no `localStorage` do navegador, separados por perfil e origem (protocolo, endereço e porta). Use sempre o mesmo endereço. Uma aba anônima, outro navegador ou outro aparelho tem sua própria base. Limpar os dados do site pode apagar os registros.
- A sincronização com o Google Sheets está desativada. Para transferir a base, use **Exportar backup** no menu ou **Backup JSON** em **Configurações**. O arquivo inclui todas as filiais, colaboradores, avaliações e evidências. Guarde-o em um local de acesso restrito.
- Em **Importar backup**, confira as quantidades no diálogo antes de confirmar. A restauração substitui toda a base local do navegador. Exporte a base de destino antes de substituir se precisar conservar os registros dela. Backups antigos de uma única base são abertos como **Filial atual** e podem ser renomeados.
- As evidências ficam gravadas quando a avaliação é salva. O limite para novos arquivos é de **512 KB por arquivo** e **1 MB** em anexos novos na mesma operação de salvar uma ocorrência. A capacidade total depende do navegador. Se uma gravação exceder a capacidade, os registros anteriores são preservados e o app avisa. Para ajustar os anexos de uma avaliação aberta, reabra a ocorrência, ajuste as evidências e tente salvar a avaliação novamente.
- O app mantém os arquivos da interface em cache via service worker. Os registros continuam no armazenamento local do navegador mesmo se o app for usado por um atalho na tela inicial.

## Roteiro de homologação

Use nomes fictícios e uma imagem de teste pequena. Repita o fluxo no desktop e no celular.

1. Selecione **Loja 28**. Abra **Equipe** e use **Novo colaborador** para cadastrar um nome fictício.
2. Em **Avaliar**, preencha **Pontos fortes**, **Pontos a desenvolver** e **Próximo passo**. Preencha **Responsável** e **Prazo** para conferir o PDI. Abra uma categoria do checklist, registre uma ocorrência e anexe uma imagem abaixo de 512 KB. Salve a ocorrência e depois **Salvar avaliação**.
3. Feche e reabra o app no mesmo navegador e endereço. Em **Histórico** (ou **Linha do tempo** no desktop), abra o relatório da avaliação que acabou de salvar. Confira a filial, o nome, o feedback, o PDI e a evidência. Use **Baixar PDF** e escolha **Salvar como PDF** na impressão do navegador.
4. Crie uma segunda filial e uma avaliação para outro nome fictício. Alterne entre as filiais com o histórico e o relatório abertos e confira se cada tela exibe apenas os registros da filial selecionada. Em uma filial vazia, confira que o relatório anterior sai de tela.
5. Exporte o backup. Abra a mesma versão em outro navegador com um perfil de teste e importe o arquivo. Feche e reabra a página. Confira as duas filiais, os nomes, as avaliações e abra uma evidência de cada filial.
6. Tente anexar um arquivo de teste maior que 512 KB. Confira o aviso e verifique se um anexo salvo anteriormente ainda aparece.

Para teste em um celular físico na mesma rede, use `python -m http.server 8080 --bind 0.0.0.0` e abra `http://<IP-do-computador>:8080` no celular, com o acesso à porta 8080 liberado na rede de teste. Use dados fictícios nesse teste. O endereço serve a interface aos dois dispositivos, e cada navegador continua com sua própria base.

## Proteções no preenchimento

- Abrir uma observação não altera a nota. Ao salvar a observação, a ocorrência é registrada; ao cancelar, a marcação, a nota e os anexos já existentes ficam como estavam.
- Ao trocar de colaborador ou filial, o rascunho fica na mesma aba, separado por filial e colaborador. Isso não substitui **Salvar avaliação**. Fechar ou recarregar a página pode perder os rascunhos.
- Ao editar uma avaliação salva, o colaborador fica bloqueado. **Limpar** encerra o preenchimento sem alterar a versão que já foi salva.
- **Prévia da arte** abre a avaliação em andamento, identificada como rascunho, sem afetar os relatórios salvos.
- A data e o mês iniciais usam a hora local do navegador.

Com o servidor local já aberto, o teste de navegação usa uma base fictícia e isolada:

```sh
python -m pip install playwright
python -m playwright install chromium
python tests/evaluation_flow.py
```
