# LeLeCao IPTV 1.1.0 — listas oficiais e administração

## O que mudou
- Todos os aparelhos consultam o mesmo catálogo oficial, mantido em banco de dados.
- Usuários comuns podem escolher uma das listas oficiais, mas não inserir, editar ou excluir listas.
- Acesso administrativo pelo próprio aplicativo com **usuário e senha**. O mestre pode criar, redefinir senhas e desativar outros administradores.
- A administração usa uma sessão autenticada gerada pelo servidor; não é necessário o usuário inserir token.
- Nenhum endereço do GitHub é mostrado no menu de atualização.
- Ao procurar atualização, o app informa quando a versão atual já é a mais recente; falha de conexão é apresentada como falha, e não confundida com ausência de atualização.
- Teste M3U e mensagens para erros HTTPS/TLS. HTTP é permitido quando o endereço público fornecido pelo administrador realmente usa HTTP; não ocorre downgrade automático de HTTPS nem desativação de certificados.
- A atualização substitui a lista pessoal antiga pelas listas oficiais. Favoritos e histórico permanecem no armazenamento, com os itens correspondentes disponíveis quando aparecem nas novas listas.

## 1. Configure a administração uma única vez

O GitHub distribui o APK, mas não oferece autenticação personalizada para editar as listas com usuário e senha. O banco Supabase armazena a lista oficial e valida o acesso. O plano gratuito sujeito a limites é suficiente para começar; confira as condições da sua conta.

1. Entre em https://supabase.com/dashboard e crie um novo projeto, por exemplo **lelecao-iptv**.
2. Aguarde o projeto ficar disponível. Defina uma senha forte para o próprio banco de dados Supabase e guarde-a em local seguro. Não confunda com a senha de login do aplicativo.
3. Abra **SQL Editor → New query** no painel. Abra o arquivo **Configurar_Supabase.sql** em um editor de texto, copie o conteúdo completo, cole no SQL Editor e clique em **Run**.
4. O script cria as estruturas privadas e as funções de acesso. Ele não cria listas de canais nem disponibiliza credenciais publicamente. A conta mestre inicial é **leleco**, com a senha inicial que você solicitou. Por segurança, no primeiro acesso o app exigirá uma senha nova de no mínimo 10 caracteres com letras e números. As senhas são armazenadas com bcrypt, e tentativas incorretas são limitadas.
5. No Supabase, abra **Connect** ou **Settings → API Keys**. Copie a **Project URL** (formato https://xxxx.supabase.co) e a chave **Publishable key**, que começa com sb_publishable_. Não copie a chave secret, service_role, senha do banco nem token de gestão.
6. Abra **Configurador_LeLeCao.html** no Chrome do seu computador. Cole os dois valores e clique em **Baixar arquivo service.json**. O arquivo é gerado localmente, sem enviar suas informações a outro servidor.
7. Acesse https://github.com/LeonardoOliveiraRosaDev/lelecao-iptv-releases/upload/main e envie o novo **service.json** para a raiz da branch main. Clique em **Commit changes**. Se precisar editar, abra o arquivo na raiz do repositório e substitua o conteúdo.
8. Aguarde a sincronização do GitHub e instale ou abra o aplicativo. Em Ajustes → Sincronizar listas, ele deve consultar o banco (inicialmente vazio).

**Não publique o arquivo SQL, o código privado da administração ou a chave de assinatura no GitHub público.** Somente o service.json criado com a chave publishable é público.

## 2. Teste a versão 1.1.0

Instale o APK sobre a versão 1.0.0, sem remover a versão anterior. Ele está assinado com a mesma chave e tem versionCode 2.

1. Abra **Ajustes → Acesso administrativo**.
2. Usuário: **leleco**. Informe a senha inicial que você escolheu; altere-a quando solicitado.
3. Toque em **Adicionar lista**. Informe o nome e a URL M3U pública/autorizada.
4. Toque em **Testar**. Se o teste funcionar, toque em **Salvar**.
5. Escolha a lista padrão, se desejado, e toque em **Publicar para todos**. Confirme.
6. Saia da administração, abra **Listas oficiais** e selecione a lista. Em outro aparelho com a versão 1.1.0, sincronize para conferir que recebeu as mesmas opções.
7. Para conceder acesso a outro administrador, use **Gerenciar administradores → Criar administrador**. Crie usuário e senha temporária forte. O novo administrador alterará a senha no primeiro acesso e poderá administrar listas, mas não poderá criar outros usuários. O mestre pode redefinir a senha ou desativar a conta.
8. Ao sair, a sessão é encerrada. O app não grava senhas de administrador.

As listas são públicas para os usuários do app e não oferecem controle de direito de acesso a streams privados. Use apenas conteúdo que você tem autorização para distribuir; não insira URL com senha, token ou credenciais Xtream. Um catálogo privado de clientes precisa de autenticação/infraestrutura de mídia separada.

## 3. Publique a atualização no GitHub

Após configurar o backend e testar o funcionamento, acesse:
https://github.com/LeonardoOliveiraRosaDev/lelecao-iptv-releases/releases/new

- Tag: v1.1.0
- Título: LeLeCao IPTV 1.1.0
- Anexe somente **LeLeCao_IPTV_v1.1.0.apk** e **update.json** desta versão.
- Publique como release mais recente (não pre-release).

O arquivo service.json deve estar na raiz da branch main, não somente na Release. Nas versões futuras, repita apenas APK + update.json. As mudanças de listas feitas no app são propagadas sem uma nova Release. O app consulta ao abrir/retornar e permite sincronizar manualmente. O GitHub e o provedor podem ter atrasos de cache.

## 4. Erro TLS ou conexão

“Unable to parse TLS packet header” geralmente significa que o servidor ou a porta respondeu em HTTP simples, embora a URL tenha sido indicada como HTTPS. Confira a URL ORIGINAL com o provedor e use o protocolo que ele fornece. Não troque HTTPS por HTTP sem confirmação. Se o endereço autorizado começar com http://, insira exatamente dessa forma. HTTPS é preferível. Se o problema persistir, informe apenas o protocolo e a porta, sem senha, token, usuário ou URL privada.

## 5. Validação

O APK foi compilado e verificado com as ferramentas Android e sua assinatura corresponde à versão inicial. A funcionalidade administrativa requer que você configure o projeto Supabase. O APK não foi executado em um dispositivo Android neste ambiente; teste o fluxo antes de distribuir. O SQL foi executado com PostgreSQL 17 local e passou nos testes de autenticação, alteração obrigatória de senha, publicação, concorrência, leitura pública, criação e desativação de administrador, rejeição de URL com credenciais, logout e bloqueio de acesso direto às tabelas. Ainda não foi integrado a um projeto Supabase real. Nenhum servidor foi criado dentro da sua conta.
