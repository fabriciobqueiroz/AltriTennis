# Altri Tennis: torneios, ranking e quadras dos condomínios

Feito no mesmo estilo do Poeira (feed no estilo Instagram, web + APK, Firebase no plano gratuito).

- **Torneios:** organizadores autorizados divulgam data, local, categorias, inscrição e vagas. A turma marca "Vou jogar", vê a previsão do tempo, abre o Maps/Waze e acha parceiro de duplas.
- **Ranking por pontos:** cada jogador lança o placar e o adversário confirma. Vitória 10 pts (+5 contra quem tinha mais pontos), derrota 2 pts se ganhou um set, 1 pt por ter jogado. Temporada por ano e ranking geral, com filtro por classe.
- **Quadras:** qualquer pessoa cadastra a quadra do condomínio e qualquer pessoa marca horário. Cada horário só aceita uma reserva; dá para marcar "Procuro parceiro" e o jogo aparece em **Jogos abertos** para outros entrarem.
- **Regulamento em PDF:** o organizador anexa o PDF (até 8 MB) ao divulgar o torneio, ou depois pelo post; os jogadores leem dentro do app (pdf.js em public/vendor). O PDF fica no Firestore em partes de 500 KB.
- **Modalidades:** ao divulgar, o organizador marca Simples Masculino/Feminino e Duplas Masculinas/Femininas/Mistas com as categorias de cada uma; as categorias das chaves são criadas sozinhas.
- **Duplas:** o jogador escolhe a categoria de duplas e procura o parceiro pelo nome; o parceiro confirma no app (faixa DUPLA no início, atividade) e só então a dupla vai para o organizador aprovar.
- **Álbum do torneio:** ao postar foto, dá para marcar o torneio; o post do torneio mostra o álbum.
- **Foto com moldura:** foto marcada num torneio aparece numa moldura com nome, data e local do torneio em cima e os patrocinadores embaixo; o botão Compartilhar gera a imagem 1080×1350 pronta para Instagram/WhatsApp.
- **Patrocinadores:** logo, nome e link (site, @instagram ou WhatsApp); aparecem no post, nas chaves, na tela cheia e no link público.
- **Inscrições com aprovação:** o jogador toca em **Inscrever-se**, escolhe a categoria e combina o pagamento; o organizador aprova (ou recusa) em **📋 Inscrições** e quem é aprovado entra sozinho na chave da categoria.
- **Chaves do torneio:** o organizador cria as categorias, inscreve os jogadores (com ou sem conta no app, simples ou duplas), escolhe cabeças de chave e sorteia o mata-mata, com BYEs automáticos. Lança placar, W.O. e horário de cada jogo; o vencedor avança sozinho. Esses jogos não contam no ranking.
- **Classificados:** qualquer pessoa anuncia raquetes, tênis, roupas, bolas e equipamentos, com até 5 fotos, preço, categoria e estado (novo, seminovo, usado). Quem compra chama o vendedor no WhatsApp; o vendedor marca como vendido.
- **Demonstração:** enquanto o Firebase não estiver configurado, o app abre com o botão "Ver demonstração" (dados de exemplo, só no aparelho).

## Endereços
- Web / iPhone: https://fabriciobqueiroz.github.io/AltriTennis/
- APK: github.com/fabriciobqueiroz/AltriTennis/releases (arquivo **altri-tennis.apk**)

## Configuração do Firebase (uma vez só, plano gratuito Spark)
1. Em **console.firebase.google.com**, toque em **Criar projeto** → nome `altri-tennis` → pode desligar o Google Analytics → Criar.
2. **App da Web:** na página do projeto, toque no ícone **</>** → apelido `Altri Tennis` → Registrar. O bloco `firebaseConfig` já está no arquivo [`public/firebase-config.js`](public/firebase-config.js).
3. **Login:** Criação → Authentication → Vamos começar → **Método de login** → ative **E-mail/senha** e **Google**. Em Authentication → Configurações → **Domínios autorizados**, adicione `fabriciobqueiroz.github.io`.
4. **Banco de dados:** Criação → Firestore Database → **Criar banco de dados** → local **southamerica-east1 (São Paulo)** → **modo de produção**.
5. **Regras:** na aba **Regras** do Firestore, apague tudo, cole o conteúdo de [`firestore.rules`](firestore.rules) e toque em **Publicar**.
6. **Administrador:** entre no app, abra seu perfil → Editar perfil e copie o **código de usuário** do final. No Firestore: **Iniciar coleção** → `admins` → ID do documento = o código → campo `ativo` = `true` → Salvar. A moderação, os pedidos de organizador e o painel aparecem no seu perfil.

## Baixar o APK (Android)
1. No celular, abra **github.com/fabriciobqueiroz/AltriTennis/releases**.
2. Toque em **altri-tennis.apk**, abra o arquivo e toque em **Instalar** (permita "instalar apps desta fonte" se o Android pedir).

A cada mudança no código o GitHub monta um APK novo sozinho (aba **Actions**, uns 5 minutos) e atualiza a versão web.

## Estrutura
| Caminho | O que é |
|---|---|
| `public/index.html` | O app inteiro (telas e funcionamento) |
| `public/firebase-config.js` | Configuração do Firebase (colar aqui) |
| `firestore.rules` | Regras de segurança do banco |
| `public/privacidade.html`, `public/excluir-conta.html` | Termos e exclusão de conta (exigidos pela Play Store) |
| `.github/workflows/apk.yml`, `web.yml` | Roteiros que montam o APK e publicam a versão web |
| `resources/android/` | Ícone e tela de abertura do Android (logo do Altri Tennis) |
| `android-debug.keystore` | Assinatura fixa do APK de teste, para as atualizações instalarem por cima |
