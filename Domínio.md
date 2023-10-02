
# Introdução
O objetivo deste documento é definir os requisitos e critérios de aceitação para o desenvolvimento de um portal de notícias usando a plataforma .NET. Este portal permitirá a publicação, edição e visualização de notícias de várias categorias.

![image](https://github.com/RafaelPontin/fiapnews/assets/16031920/c8397875-4a08-4931-a5d4-75ef36a22e7a)


# Levantamento de Requisitos para o Portal de Notícias

## Introdução

O objetivo deste documento é definir os requisitos e critérios de aceitação para o desenvolvimento de um portal de notícias usando a plataforma .NET. Este portal permitirá a publicação, edição e visualização de notícias de várias categorias, além de oferecer opções de assinatura com planos básicos e premium.

## Requisitos Funcionais

1. **Gerenciamento de Usuários**
   - Os usuários podem se cadastrar, fazer login e recuperar suas senhas.
   - Existem três tipos de usuários: administradores, autores e assinantes.
   - Os administradores têm acesso completo ao sistema.
   - Os autores podem criar e editar notícias.
   - Os assinantes podem comentar em notícias.

2. **Categorias de Notícias**
   - As notícias devem ser categorizadas por assunto (por exemplo, política, esportes, tecnologia, entretenimento).
   - Os administradores podem adicionar, editar e excluir categorias.

3. **Gerenciamento de Notícias**
   - Os autores podem criar, editar e excluir notícias.
   - Cada notícia deve ter os seguintes campos: título, subtítulo, conteúdo, lead, imagens, autor, categoria, data e hora de criação, notícias relacionadas, tags e região associada.
   - Os usuários podem visualizar as notícias por categoria e data de publicação.

4. **Comentários**
   - Os assinantes podem comentar em notícias.
   - Os comentários podem ser moderados pelos administradores antes da publicação.

5. **Pesquisa**
   - Os usuários podem pesquisar notícias por palavras-chave, categorias e datas.

6. **Integração de Mídia Social**
   - Permitir compartilhamento de notícias em plataformas de mídia social, como Facebook e Twitter.

## Requisitos de Assinatura

7. **Gerenciamento de Assinaturas**
   - Os assinantes têm um perfil que inclui informações como nome, foto, e-mail e cidade.
   - Os assinantes podem escolher entre uma assinatura básica ou premium.
   - Os assinantes podem optar por um plano de assinatura mensal, semestral ou anual.
   - Cada plano de assinatura deve ter um preço associado.

## Requisitos de Autor

8. **Autores**
   - Os autores têm um perfil que inclui informações como nome, redes sociais, descrição, e-mail e foto.

## Requisitos de Anúncios

9. **Anúncios**
    - Os administradores podem gerenciar anúncios que incluem nome do produto, imagem, descrição, link, data de início e data de término da validade.

## Critérios de Aceitação

Os seguintes critérios devem ser atendidos para considerar o portal de notícias como completo:

1. Os usuários podem se cadastrar, fazer login e recuperar suas senhas com sucesso.

2. Os administradores podem adicionar, editar e excluir categorias.

3. Os autores podem criar, editar e excluir notícias com sucesso.

4. Os assinantes podem escolher entre uma assinatura básica ou premium.

5. Os assinantes podem optar por um plano de assinatura mensal, semestral ou anual.

6. O preço correto é aplicado de acordo com o plano de assinatura selecionado.

7. Os assinantes podem comentar em notícias, e os comentários podem ser moderados.

8. A funcionalidade de pesquisa retorna resultados relevantes.

9. O compartilhamento de notícias em mídias sociais funciona conforme o esperado.

10. O portal é responsivo e funciona bem em dispositivos móveis e desktop.

11. As medidas de segurança estão implementadas e eficazes.

12. O portal é capaz de lidar com um aumento no tráfego.

13. O sistema é escalável para adicionar mais notícias, usuários, assinaturas e anúncios.

Certifique-se de discutir e revisar esses requisitos com a equipe de desenvolvimento para garantir que todos estejam alinhados com as expectativas do projeto.
