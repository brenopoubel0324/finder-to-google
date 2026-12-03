<a name="instalar-o-apk-de-lançamento"></a>

# Instalar e atualizar o Finder to Google

## Escolha o instalador

A versão disponível para **teste público** é a
[v1.1.0-rc.5](https://github.com/brenopoubel0324/finder-to-google/releases/tag/v1.1.0-rc.5).
O lançamento estável ainda está em validação.

- **Instalação nova ou atualização da linha release:** [APK release](https://raw.githubusercontent.com/brenopoubel0324/finder-to-google/096482ef317b8b5125037058e600423ee284a2a5/Finder-to-Google-1.1.0-rc.5-release.apk) · [SHA-256 release](https://raw.githubusercontent.com/brenopoubel0324/finder-to-google/096482ef317b8b5125037058e600423ee284a2a5/Finder-to-Google-1.1.0-rc.5-release.apk.sha256).
- **Instalação debug existente:** [APK debug](https://raw.githubusercontent.com/brenopoubel0324/finder-to-google/096482ef317b8b5125037058e600423ee284a2a5/Finder-to-Google-1.1.0-rc.5-debug.apk) · [SHA-256 debug](https://raw.githubusercontent.com/brenopoubel0324/finder-to-google/096482ef317b8b5125037058e600423ee284a2a5/Finder-to-Google-1.1.0-rc.5-debug.apk.sha256).

A variante release da rc.5 é assinada com o certificado da linha release.
Ambas as variantes da rc.5 são candidatas de teste.

**Migração com backup em desenvolvimento.** Quando tiver os dois APKs
correspondentes à candidata **1.1.1-rc.2**, código 9, atualize primeiro a
instalação debug e verifique o JSON exportado em **Configurações → Backup e
migração**. Em seguida, siga o [roteiro de migração](MIGRACAO_DEBUG_RELEASE.md)
para instalar e importar na variante release. Para versões antigas sem
exportação, use o procedimento manual abaixo.

## Antes de instalar

- Android 10 ou superior; Google App e um navegador que abra HTTP/HTTPS devem estar instalados e habilitados.
- Confira nome, tamanho e SHA-256 com os arquivos publicados. A assinatura definitiva tem SHA-256 `a99bd676fb3a8603605fd94e2fd0cbc7cf36f9d313623931635fa4e1780741c8`.
- Não é necessário root, ADB, acessibilidade ou app adicional durante o uso.

## Se você usa o APK debug

Para atualizar sua instalação debug, escolha o APK debug da rc.5 com o
mesmo certificado. Para migrar manualmente para a linha release, siga
os passos abaixo.

Debug e release têm o mesmo identificador, mas certificados diferentes. O Android não permite instalar a release por cima do debug.

1. Anote o navegador escolhido, se a compatibilidade está ligada e os padrões personalizados em Configurações → Padrões de links. Diagnóstico não é backup das configurações.
2. Escolha seu navegador habitual como padrão nas configurações do Android.
3. Desinstale o debug apenas quando estiver pronto para perder seus dados locais.
4. Instale a release e refaça as escolhas anotadas. Não há migração automática entre essas assinaturas.

Se você já usa release com a chave definitiva, instale a nova release por cima: as preferências são preservadas. Uma versão antiga com código menor não instala como atualização; rollback exige nova compilação com a mesma chave e código maior.

## Instalação e configuração

1. Baixe o APK. Se o Android solicitar, autorize instalar aplicativos pela fonte usada. Proteções Samsung ou políticas de administrador podem exigir ajuste manual pelo proprietário; o app não altera essas proteções.
2. Abra Finder to Google e siga Configurar em 3 etapas.
3. Escolha o navegador para links comuns e conceda ao Finder to Google o papel de navegador padrão no diálogo Android.
4. No passo de teste, ligue Compatibilidade com Finder se precisar reconhecer o padrão Samsung com origem desconhecida. Em instalação nova essa opção fica desligada até sua escolha.
5. Abra o Finder, pesquise `teste` e toque na sugestão da web. Confira que abriu resultados no Google App. O teste direto do Google na Ajuda verifica somente o destino.
6. Abra um link comum em outro aplicativo e confira o navegador escolhido. App Links verificados podem abrir diretamente em outros apps, conforme o Android.

Se uma pesquisa do Finder abrir no navegador, use Ajuda → Pesquisa do Finder abre no navegador. O ajuste guiado permite aprender um novo identificador de link sem recompilar. Mudanças no formato geral do link podem exigir uma atualização.

## Ajuda e remoção

Google indisponível: a URL original vai ao navegador selecionado. Navegador indisponível: uma tela de recuperação permite escolher outro. Para suporte, informe versão do app, modelo e versões do Android/One UI; diagnóstico é opcional e fica em Ajuda → Detalhes para suporte.

Para deixar de usar o roteador, escolha outro navegador em Configurações do Android → Aplicativos → Escolher aplicativos padrão → Aplicativo de navegador. Depois, se desejar, desinstale. Não é preciso desligar um serviço em segundo plano.

Consulte a [política de privacidade](PRIVACIDADE.md) e o [roteiro de validação](LANCAMENTO_1.1.0.md).
