Projeto Página Simples com Bootstrap
Descrição

Este projeto é uma página web simples inspirada na interface do Google, construída com HTML5 e Bootstrap 5. Ele apresenta uma estrutura básica com cabeçalho, área central com logo e campo de busca, botões de ação e rodapé fixado no final da página.

O objetivo principal é demonstrar o uso de componentes e utilitários do Bootstrap para criar uma página responsiva, acessível e visualmente limpa.

Tecnologias Utilizadas

HTML5: Estrutura da página.

Bootstrap 5.3: Framework CSS para estilização, responsividade e componentes prontos.

Estrutura do Código

Cabeçalho (Header)
Utiliza d-flex e justify-content-end para alinhar os links de navegação à direita, com espaçamento (gap-3) entre eles.

Área central

Imagem centralizada usando text-center, mx-auto e d-block.

Campo de busca estilizado com form-control para padrão Bootstrap e responsividade, com aria-label para acessibilidade.

Botões de pesquisa
Centralizados com container-fluid e justify-content-center. Usam classes btn-outline-success e btn-outline-secondary para visual distinto e margens para espaçamento.

Rodapé
Fixado ao final da página com mt-auto no contexto do flexbox aplicado ao body (d-flex flex-column min-vh-100).
Utiliza grid Bootstrap (row e col-6 col-md-3) para organização responsiva dos links.

Funcionalidades e Responsividade

Layout responsivo que adapta colunas e centralizações conforme a largura da tela.

Uso consistente dos utilitários de margem, padding e alinhamento do Bootstrap para manter espaçamento uniforme.

Acessibilidade aprimorada com aria-label no campo de busca, permitindo que leitores de tela compreendam o propósito do input.

Pontos de Melhoria

Substituir múltiplos <br> por utilitários de espaçamento do Bootstrap para melhor controle e semântica.

Adicionar descrição no atributo alt da imagem para melhorar a acessibilidade.

Incluir labels visuais ou escondidos para inputs para aumentar a compatibilidade com tecnologias assistivas.

Como Usar

Abra o arquivo index.html no navegador.

A página exibirá o cabeçalho, a área central com o campo de busca e os botões, e o rodapé fixado.

O layout se ajustará automaticamente para diferentes tamanhos de tela graças ao Bootstrap.

Licença

Este projeto é aberto e pode ser utilizado e modificado livremente.
