Termos de serviço corporativos do GitHub - Documentos do GitHub(function(){
var MODES=["auto","light","dark"],THEMES=["light","dark","dark\_dimmed","dark\_high\_contrast"],D={"colorMode":"auto","lightTheme":"light","darkTheme":"dark"};
var css=D;
try{
var m=document.cookie.match(new RegExp('(?:^|; )'+"color\_mode"+'=([^;]\*)'));
if(m){
var p=JSON.parse(decodeURIComponent(m[1]));
var fMode=function(x){return MODES.indexOf(x)\>-1?x:null;};
var fTheme=function(t){if(!t)return null;if(THEMES.indexOf(t.name)\>-1)return t.name;if(THEMES.indexOf(t.color\_mode)\>-1)return t.color\_mode;return null;};
css={colorMode:fMode(p.color\_mode)||D.colorMode,lightTheme:fTheme(p.light\_theme)||D.lightTheme,darkTheme:fTheme(p.dark\_theme)||D.darkTheme};
}
}catch(e){}
try{
var h=document.documentElement;
var q=window.matchMedia?window.matchMedia('(prefers-color-scheme: dark)'):null;
var apply=function(){
var night=css.colorMode==='auto'?!!(q&&q.matches):css.colorMode==='dark';
var theme=night?css.darkTheme:css.lightTheme;
var mode=theme.indexOf('dark')===0?'dark':'light';
h.setAttribute('data-color-mode',mode);
h.setAttribute('data-'+mode+'-theme',theme);
};
h.setAttribute('data-color-mode-preference',css.colorMode);
h.setAttribute('data-light-theme',css.lightTheme);
h.setAttribute('data-dark-theme',css.darkTheme);
apply();
if(css.colorMode==='auto'&&q){
if(q.addEventListener)q.addEventListener('change',apply);
else if(q.addListener)q.addListener(apply);
}
}catch(e){}
})();

[Skip to main content](#main-content)

[Skip to content](#main-content)

Barra lateral do recolhimento

Expandir barra lateral

1. [Página Inicial](/pt)
2. [Política do site](/pt/site-policy)
3. [Termos do GitHub](/pt/site-policy/github-terms)
4. Termos de serviço corporativos do GitHub

[Site policy](/pt/site-policy)
----------

Neste artigo

Termos de serviço corporativos do GitHub
==========

Copiar Markdown

Copiar MarkdownPode ser usado com qualquer LLM[Exibir como Markdown (abre na nova guia)Abrir página em outra guia](/api/article/body?pathname=/pt/site-policy/github-terms/github-corporate-terms-of-service)[Pergunte ao Copilot (abre na nova guia)Abra diretamente no Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fpt%2Fsite-policy%2Fgithub-terms%2Fgithub-corporate-terms-of-service.md)

Neste artigo
----------

* [Termos de serviço corporativos do GitHub](#github-corporate-terms-of-service)

* [R. Definições](#a-definitions)

* [B. Termos da conta](#b-account-terms)

* [C. Conformidade com as Leis; Uso Aceitável; Privacidade](#c-compliance-with-laws-acceptable-use-privacy)

* [D. Responsabilidade de Conteúdo; Propriedade; Direitos de licença](#d-content-responsibility-ownership-license-rights)

* [E. Repositórios Privados](#e-private-repositories)

* [F. Notificação de Propriedade Intelectual](#f-intellectual-property-notice)

* [G. Termos Adicionais do Produto GitHub](#g-github-additional-product-terms)

* [H. Licenças de Assinatura](#h-subscription-licenses)

* [I. Afiliadas](#i-affiliates)

* [J. Pagamento](#j-payment)

* [K. Vigência; Rescisão; Suspensão](#k-term-termination-suspension)

* [L. Comunicações com o GitHub](#l-communications-with-github)

* [m. Garantia Limitada; Isenção de Responsabilidade](#m-limited-warranty-disclaimer)

* [N. Limitações de Responsabilidade](#n-limitations-of-liability)

* [O. Defesa em Requerimentos Judiciais ou Extrajudiciais; Quitação](#o-defense-of-claims-release)

* [P. Confidencialidade](#p-confidentiality)

* [P. Serviços Profissionais](#q-professional-services)

* [R. Alterações no Serviço ou Termos](#r-changes-to-the-service-or-terms)

* [S. Suporte](#s-support)

* [T. Disposições Gerais](#t-miscellaneous)

Observação

Os termos de serviço corporativos do GitHub foram preteridos desde 30 de novembro de 2021 e não são mais usados para novos clientes. Os termos abaixo se aplicam *apenas* aos clientes do GitHub com contratos assinados que fazem referência explícita aos Termos de Serviço Corporativos. Todos os outros clientes de empresas ou instituições são direcionados para os termos do Contrato de Cliente do GitHub, disponíveis em [github.com/customer-terms](https://github.com/customer-terms).

[Termos de serviço corporativos do GitHub](#github-corporate-terms-of-service)
----------

Data de Início de Vigência da Versão: 16 de novembro de 2020

Este Contrato se aplica às seguintes ofertas do GitHub, conforme definido abaixo (coletivamente, **“Produtos”**):

* O Serviço;
* Quaisquer Pré-visualizações Beta;
* Qualquer Suporte relacionado; e
* Quaisquer Serviços Profissionais relacionados.

[R. Definições](#a-definitions)
----------

**“Afiliada”** significa qualquer entidade que controle direta ou indiretamente, seja controlada ou esteja sob controle comum com uma parte, considerando que “controle” significa ter mais de 50% (cinquenta por cento) de propriedade ou o direito de administrar a entidade.

**“Contrato”** significa, coletivamente, todos os termos, as condições, as notificações contidas ou referenciadas neste documento e todas as outras regras operacionais, políticas e procedimentos que o GitHub pode publicar de tempos em tempos no Serviço. As políticas do site do GitHub estão disponíveis em [https://docs.github.com/categories/site-policy](/pt/site-policy).

**“Todos os Usuários”** são, coletivamente, Usuários do Cliente e Usuários Externos que usam o Serviço.

**“Américas”** refere-se aos Estados Unidos, Canadá, México ou um país da América Central ou do Sul ou Caribe.

**“Visualizações Beta”** significa software, serviços ou recursos identificados como alfa, beta, visualização, acesso antecipado ou avaliação, ou palavras ou frases com significados semelhantes.

**“Informação Confidencial”** significa todas as informações não públicas divulgadas por uma das Partes às outras, sejam elas por escrito, verbalmente ou por outros meios, designadas como confidenciais ou que a Parte receptora saiba ou deveria razoavelmente saber, nas circunstâncias que cercam a divulgação e a natureza das informações, que são confidenciais para a Parte divulgadora. Para evitar dúvidas, nenhum Conteúdo publicado no Serviço será considerado Informação Confidencial, exceto o Conteúdo do Cliente armazenado exclusivamente nos Repositórios Privados do Cliente. Informações Confidenciais não incluem qualquer informação que (i) foi ou se torne publicamente conhecida sem culpa da parte receptora; (ii) era legitimamente conhecido ou torna-se legitimamente conhecido pela Parte receptora sem restrição confidencial ou proprietária de uma fonte diferente da parte divulgadora que tem o direito de divulgá-lo; (iii) seja aprovado pela Parte divulgadora para divulgação sem restrição em um documento escrito que seja assinado por um funcionário devidamente autorizado de tal Parte divulgadora; (iv) a Parte receptora desenvolve independentemente sem acesso ou uso das Informações Confidenciais da outra Parte; ou (v) é ou foi armazenado ou publicado no Serviço e fora dos Repositórios Privados do Cliente.

**“Conteúdo”** significa, sem limitação, código, texto, dados, artigos, imagens, pacotes, fotografias, gráficos, softwares, aplicativos, designs, recursos e outros materiais que são apresentados, exibidos ou disponibilizados por meio do Serviço.

**“Conta Corporativa”** significa uma conta criada por um Usuário em nome de uma entidade.

**“Cliente”** significa a empresa ou organização que celebrou este Contrato com o GitHub clicando no botão “CONCORDO” ou semelhante ou acessando os Produtos.

**“Conteúdo do Cliente”** significa Conteúdo que o Cliente cria, possui ou sobre o qual detém os direitos.

**“Documentação”** significa quaisquer manuais, documentação e outros materiais de apoio relacionados aos Produtos que o GitHub fornece ou disponibiliza ao Cliente.

**“Data de Início de Vigência”** é a data na qual o Cliente (i) clica em “Concordo” com os termos e condições deste Contrato ou (ii) faz o primeiro pedido de Produtos, o que ocorrer primeiro.

**“Usuário Externo”** significa um indivíduo, não incluindo os Usuários do Cliente, que visitam ou usam o Serviço.

**“Comentários”** são quaisquer ideias, know-how, algoritmos, contribuições de código, sugestões, solicitações de aprimoramento, recomendações ou qualquer outro feedback sobre produtos ou serviços do GitHub.

**“Taxas”** são as taxas que o Cliente deve pagar ao GitHub para (i) usar os Produtos durante a Vigência aplicável ou (ii) receber Serviços Profissionais, pois tais taxas estão refletidas em um Formulário de Pedido ou SOW.

**“Fork”** significa copiar o Conteúdo de um repositório para outro repositório.

**“GitHub”** significa a GitHub, Inc., suas Afiliadas e seus Representantes.

**“Conteúdo do GitHub”** significa Conteúdo que o GitHub cria, possui ou sobre o qual detém os direitos.

**“Conta de Máquina”** significa uma conta registrada por um indivíduo que aceita os termos de serviço aplicáveis em nome da Conta da Máquina, fornece um endereço de email válido e é responsável por suas ações. Uma Conta de Máquina é usada exclusivamente para realizar tarefas automatizadas. Vários usuários podem direcionar as ações de uma conta de máquina, mas o proprietário da conta é o responsável final pelas ações da máquina.

**“Formulário de Pedido”** significa a documentação escrita ou eletrônica (incluindo uma cotação) que as Partes podem usar para solicitar os Produtos.

**“Organização”** significa um espaço de trabalho compartilhado que pode ser associado a uma única entidade ou a um ou mais Usuários, onde vários Usuários podem colaborar em vários projetos ao mesmo tempo. Um usuário pode ser membro de mais de uma organização.

**“Repositório Privado”** significa um repositório que permite a um Usuário controlar o acesso ao Conteúdo.

**“Serviços Profissionais”** referem-se a treinamento, consultoria ou serviços de implementação que o GitHub fornece ao Cliente de acordo com uma SOW assinada mutuamente. Os Serviços Profissionais não incluem Suporte.

**“Repositório Público”** significa um repositório cujo Conteúdo é visível para Todos os Usuários.

**“Representantes”** são os funcionários, executivos, agentes, prestadores de serviços independentes, assessores e consultores jurídicos e financeiros de uma Parte.

**“Extração”** significa extrair dados do Serviço por meio de um processo automatizado, como um bot ou rastreador da Web, e não inclui a coleta de informações por meio da API do GitHub.

**“Serviço”** refere-se ao serviço hospedado do GitHub e qualquer Documentação aplicável.

**“SOW”** é uma declaração de trabalho assinada mutuamente, detalhando os Serviços Profissionais que o GitHub executará, quaisquer Taxas relacionadas e as obrigações relacionadas de cada parte.

**“Licença de Assinatura”** é a licença atribuída a cada Usuário para instalar, operar, acessar e usar o Serviço em nome do Cliente. O Cliente pode atribuir apenas uma Licença de Assinatura por Usuário em suas Organizações. Para maior clareza, uma vez que o Cliente atribui uma Licença de Assinatura a um Usuário, o Cliente está proibido de bifurcar a Licença de Assinatura para que um Usuário possa usar uma Licença de Assinatura em uma Organização enquanto outro Usuário usa a mesma Licença de Assinatura em outra Organização.

**“Suporte”** significa suporte técnico para o Serviço que o GitHub pode fornecer.

**“Usuário”** é um indivíduo ou Conta de Máquina que (a) acessa ou usa o Serviço, (b) acessa ou usa qualquer parte da conta do Cliente ou (c) direciona o uso da conta do Cliente no desempenho de funções, em cada caso em nome do Cliente. O número de Usuários não deve exceder o número de Licenças de Assinatura que o Cliente adquiriu.

**“Conteúdo Gerado por Usuários”** refere-se ao Conteúdo criado ou de propriedade de terceiros ou Usuário Externo.

[B. Termos da conta](#b-account-terms)
----------

### [1. Controles de Contas.](#1-account-controls) ###

* *Usuários*. O Cliente reconhece que os Usuários mantêm o controle administrativo final sobre suas contas individuais e o Conteúdo dentro delas. Os [Termos de Serviço Padrão do GitHub](/pt/site-policy/github-terms/github-terms-of-service) regem o uso que os Usuários fazem do Serviço, exceto com relação às atividades dos Usuários previstos na Seção B.

* *Organizações.* O Cliente mantém o controle administrativo final sobre qualquer Organização criada em nome do Cliente e Conteúdo Gerado pelo Usuário postado nos repositórios dentro de suas Organizações, sujeito a esta Seção B. Esta Seção B regerá o uso das Organizações do Cliente.

### [2. Requisitos da Conta](#2-account-requirements) ###

Para criar uma conta, o Cliente deve aderir ao seguinte:

* O cliente não deve criar uma conta para uso de qualquer pessoa menor de 13 anos. Se o GitHub souber de qualquer usuário com menos de 13 anos, ele encerrará a conta desse usuário imediatamente. Se o Cliente ou seus Usuários estiverem localizados em um país fora dos Estados Unidos, a idade mínima desse país pode ser maior; nesse caso, o Cliente é responsável por cumprir as leis desse país.

* O login de um usuário não pode ser compartilhado por várias pessoas.

* O Cliente não deve usar os Produtos (a) em violação das leis de controle de exportação ou sanções dos Estados Unidos nem de qualquer outra jurisdição aplicável; (b) se estiver localizado ou se for normalmente residente em um país ou território sujeito a sanções abrangentes ou administradas pela Agência de Controle de Ativos Estrangeiros (OFAC) ou (c) se for ou estiver trabalhando em nome de um [Cidadão Especialmente Designado (SDN)](https://www.treasury.gov/resource-center/sanctions/SDN-List/Pages/default.aspx) ou uma pessoa sujeita a bloqueios semelhantes ou proibições de partes negadas. Para obter mais informações, consulte a [Política de Controles de Exportação](/pt/site-policy/other-site-policies/github-and-trade-controls).

### [3. Segurança da Conta](#3-account-security) ###

O Cliente é responsável: (i) por todo o Conteúdo postado e atividade que ocorra em sua Conta corporativa; (ii) por manter a segurança das credenciais de logon de sua conta; e (iii) por [notificar prontamente o GitHub](https://github.com/contact) ao tomar conhecimento de qualquer uso ou acesso não autorizado ao Serviço por meio de sua conta. O GitHub não será responsável por qualquer perda ou dano por falha do Cliente em cumprir esta Seção B.

### [4. Termos de Terceiros](#4-third-party-terms) ###

Em algumas situações, os termos de terceiros podem se aplicar ao uso do GitHub pelo Cliente. Por exemplo, o Cliente pode ser membro de uma Organização com seus próprios termos ou contratos de licença; O Cliente pode baixar um aplicativo que se integra ao Serviço; ou o Cliente pode usar o Serviço para se autenticar em outro serviço. Embora este Contrato seja o acordo total do GitHub com o Cliente, os termos de outras partes regem seus relacionamentos com o Cliente.

### [5. Termos do Governo Federal dos EUA](#5-us-federal-government-terms) ###

Se o Cliente for uma instituição governamental dos EUA ou acessar ou usar o Serviço em uma capacidade governamental, a [Emenda do Governo Federal dos EUA](/pt/site-policy/site-policy-deprecated/amendment-to-github-terms-of-service-applicable-to-us-federal-government-users) será aplicável, e o Cliente concorda com suas disposições.

### [6. Contrato de Nível de Serviço do Enterprise Cloud](#6-enterprise-cloud-service-level-agreement) ###

O compromisso de tempo de atividade trimestral do GitHub para o GitHub Enterprise Cloud é fornecido no [Contrato de Nível de Serviço Corporativo](/pt/site-policy/site-policy-deprecated/github-enterprise-service-level-agreement). Se o Cliente se inscreveu no GitHub Enterprise Cloud, o Cliente terá direito a um crédito de serviço se o GitHub não atender ao seu nível de serviço.

[C. Conformidade com as Leis; Uso Aceitável; Privacidade](#c-compliance-with-laws-acceptable-use-privacy)
----------

### [1. Conformidade com Leis e Regulamentos](#1-compliance-with-laws-and-regulations) ###

O uso dos Produtos pelo Cliente não deve violar nenhuma lei aplicável, incluindo leis de direitos autorais ou marcas registradas, leis de controle de exportação ou regulamentos em sua jurisdição.

### [2. Uso Aceitável](#2-acceptable-use) ###

O uso que o Cliente faz do Serviço deve estar em conformidade com as [Políticas de Uso Aceitável do GitHub](/pt/site-policy/acceptable-use-policies/github-acceptable-use-policies) e [Diretrizes da Comunidade do GitHub](/pt/site-policy/github-terms/github-community-guidelines). O Cliente não deve usar o Serviço em qualquer jurisdição para conteúdo ou atividade ilegal, obscena, ofensiva ou fraudulenta, como advogar ou causar danos, interferir ou violar a integridade ou segurança de uma rede ou sistema, evitar filtros, enviar mensagens não solicitadas, abusivas, ou mensagens enganosas, vírus ou código nocivo, ou violar direitos de terceiros.

### [3. Privacidade](#3-privacy) ###

A [Política de Privacidade do GitHub](/pt/site-policy/privacy-policies/github-general-privacy-statement) e o [Contrato de Proteção de Dados do GitHub](https://github.com/customer-terms) fornecem uma notificação detalhada sobre as práticas de privacidade e uso de dados do GitHub, bem como as obrigações de processamento e segurança do GitHub em relação aos Dados Pessoais do Cliente. Qualquer pessoa, entidade ou serviço que coleta dados do Serviço deve cumprir a Política de Privacidade do GitHub, especialmente no que diz respeito à coleta de dados pessoais (conforme definido na Política de Privacidade do GitHub). Se o Cliente coletar quaisquer informações pessoais do GitHub, ele as usará apenas para a finalidade para a qual o Usuário Externo as autorizou. O Cliente protegerá razoavelmente tais Informações Pessoais e responderá prontamente a reclamações, solicitações de remoção e solicitações de "não entre em contato" do GitHub ou de Usuários Externos.

[D. Responsabilidade de Conteúdo; Propriedade; Direitos de licença](#d-content-responsibility-ownership-license-rights)
----------

### [1. Responsabilidade pelo Conteúdo Gerado pelo Usuário](#1-responsibility-for-user-generated-content) ###

O Cliente pode criar ou fazer upload de Conteúdo Gerado pelo Usuário enquanto estiver usando o Serviço. O Cliente é o único responsável por qualquer Conteúdo Gerado pelo Usuário que publicar, carregar, vincular ou de outra forma disponibilizar por meio do Serviço, independentemente da forma desse Conteúdo Gerado pelo Usuário. O GitHub não é responsável por qualquer exibição pública ou uso indevido de Conteúdo Gerado pelo Usuário.

### [2. Propriedade do Conteúdo, Direito de Postagem e Outorgas de Licença](#2-ownership-of-content-right-to-post-and-license-grants) ###

O Cliente mantém a propriedade do Conteúdo do Cliente que o Cliente cria ou possui. O Cliente reconhece que: (a) é responsável pelo Conteúdo do Cliente, (b) enviará apenas o Conteúdo do Cliente que o Cliente tem o direito de postar (incluindo Conteúdo de terceiros ou Gerado pelo Usuário) e (c) o Cliente cumprirá integralmente quaisquer licenças de terceiros relacionadas ao Conteúdo do Cliente que ele publica.
O Cliente concede os direitos estabelecidos nas Seções D.3 a D.6, gratuitamente e para os propósitos identificados nessas seções até que o Cliente remova o Conteúdo do Cliente dos servidores do GitHub, exceto pelo Conteúdo que o Cliente postou publicamente e que os Usuários Externos ter bifurcado, caso em que a licença é perpétua até o momento em que todos os bifurcações do conteúdo do cliente forem removidos dos servidores do GitHub. Se o Cliente carregar o Conteúdo do Cliente que já vem com uma licença que concede ao GitHub as permissões necessárias para executar o Serviço, nenhuma licença adicional é necessária.

### [3. Outorga de Licença para Nós](#3-license-grant-to-us) ###

O Cliente concede ao GitHub o direito de armazenar, arquivar, analisar e exibir o Conteúdo do Cliente e fazer cópias incidentais, somente conforme necessário para fornecer o Serviço, incluindo a melhoria do Serviço ao longo do tempo. Esta licença inclui o direito de copiar o Conteúdo do Cliente para o banco de dados do GitHub e fazer backups; exibir o Conteúdo do Cliente para o Cliente e aqueles a quem o Cliente optar por mostrá-lo; analisar o Conteúdo do Cliente em um índice de pesquisa ou analisá-lo de outra forma nos servidores do GitHub; compartilhar o Conteúdo do Cliente com Usuários Externos com os quais o Cliente opta por compartilhá-lo; e executar o Conteúdo do Cliente, caso seja algo como música ou vídeo. Esses direitos se aplicam a repositórios públicos e privados. Esta licença não concede ao GitHub o direito de vender Conteúdo do Cliente. Também não concede ao GitHub o direito de distribuir ou usar o Conteúdo do Cliente fora de nossa prestação do Serviço, exceto que, como parte do direito de arquivar o Conteúdo do Cliente, o GitHub pode permitir que nossos parceiros armazenem e arquivem o Conteúdo do Cliente em repositórios públicos em conexão com o GitHub Arctic Code Vault e o GitHub Archive Program. O Cliente concede ao GitHub os direitos necessários para usar o Conteúdo do Cliente sem atribuição e para fazer adaptações razoáveis do Conteúdo do Cliente conforme necessário para fornecer o Serviço.

### [4. Outorga de Licença para Usuários Externos](#4-license-grant-to-external-users) ###

Qualquer Conteúdo que o Cliente publique publicamente, incluindo questões, comentários e contribuições para repositórios de Usuários Externos, pode ser visto por outros. Ao configurar seus repositórios para serem visualizados publicamente, o Cliente concorda em permitir que Usuários Externos visualizem e bifurquem os repositórios do Cliente.
Se o Cliente definir suas páginas e repositórios para serem visualizados publicamente, o Cliente concederá aos Usuários Externos uma licença mundial não exclusiva para usar, exibir e executar o Conteúdo do Cliente por meio do Serviço e reproduzir o Conteúdo do Cliente apenas no Serviço, conforme permitido por meio da funcionalidade fornecida pelo GitHub (por exemplo, através de Bifurcação). O Cliente poderá conceder direitos adicionais ao Conteúdo do cliente se adotar uma licença. Se o Cliente estiver fazendo upload de Conteúdo do Cliente que ele não criou ou possui, o Cliente é responsável por garantir que o Conteúdo do Cliente carregado seja licenciado sob termos que concedam essas permissões a Usuários Externos

### [5. Contribuições Segundo a Licença de Repositório](#5-contributions-under-repository-license) ###

Sempre que o Cliente adiciona Conteúdo a um repositório contendo aviso de uma licença, ele licencia esse Conteúdo sob os mesmos termos e concorda que tem o direito de licenciar esse Conteúdo sob esses termos. Se o Cliente tiver um contrato separado para licenciar esse Conteúdo sob termos diferentes, como um contrato de licença de colaborador, esse contrato prevalecerá.

### [6. Direitos Morais](#6-moral-rights) ###

O Cliente retém todos os direitos morais sobre o Conteúdo do Cliente que ele carrega, publica ou envia para qualquer parte do Serviço, incluindo os direitos de integridade e atribuição. No entanto, o Cliente renuncia a esses direitos e concorda em não reivindicá-los contra o GitHub, apenas para permitir que o GitHub exerça razoavelmente os direitos concedidos na Seção D, mas não de outra forma.

[E. Repositórios Privados](#e-private-repositories)
----------

### [1. Controle](#1-control) ###

O Cliente é responsável por gerenciar o acesso aos seus Repositórios Privados, incluindo convites, controle administrativo de Organizações e equipes e de acesso.

### [2. Confidencialidade](#2-confidentiality) ###

O GitHub considera o Conteúdo do Cliente nos Repositórios Privados do Cliente como Informações Confidenciais do Cliente. O GitHub protegerá e manterá estritamente confidencial o Conteúdo do Cliente de Repositórios Privados de acordo com a Seção P.

### [3. Acesso](#3-access) ###

A equipe do GitHub só pode acessar os Repositórios Privados do Cliente nas situações descritas na [Política de Privacidade](/pt/site-policy/privacy-policies/github-general-privacy-statement#private-repositories-github-access).

O Cliente pode optar por habilitar acesso adicional aos seus Repositórios Privados. Por exemplo, o Cliente pode habilitar vários serviços ou recursos do GitHub que exigem direitos adicionais ao Conteúdo do Cliente em Repositórios Privados. Esses direitos podem variar dependendo do serviço ou recurso, mas o GitHub continuará a tratar o Conteúdo do Cliente nos Repositórios Privados do Cliente como Informações Confidenciais do Cliente. Se esses serviços ou recursos exigirem direitos além daqueles necessários para fornecer o Serviço, o GitHub fornecerá uma explicação desses direitos.

Além disso, podemos ser [compelidos por lei](/pt/site-policy/privacy-policies/github-general-privacy-statement#sharing-of-personal-data) a divulgar o conteúdo de seus repositórios privados.

O GitHub fornecerá uma notificação sobre nosso acesso ao conteúdo do repositório privado, exceto [para divulgação legal](/pt/site-policy/privacy-policies/github-general-privacy-statement#sharing-of-personal-data), para cumprir nossas obrigações legais ou se vinculado por requisitos legais, para verificação automatizada ou em resposta a uma ameaça à segurança ou outro risco à segurança.

[F. Notificação de Propriedade Intelectual](#f-intellectual-property-notice)
----------

### [1. Direitos do GitHub ao Conteúdo](#1-githubs-rights-to-content) ###

A aparência do Serviço é copyright © GitHub, Inc. Todos os direitos reservados. O Cliente não pode duplicar, copiar ou reutilizar qualquer parte do HTML/CSS, JavaScript ou elementos ou conceitos de design visual sem permissão expressa por escrito do GitHub.

### [2. Marcas e Logotipos do GitHub](#2-github-trademarks-and-logos) ###

Se o Cliente quiser usar as marcas registradas do GitHub, ele deverá seguir todas as diretrizes de marca registrada do GitHub, incluindo aquelas contidas na [página de logotipos](https://github.com/logos) do GitHub.

### [3. Políticas de Licença do GitHub](#3-license-to-github-policies) ###

Este Contrato é licenciado segundo a [Licença Creative Commons Zero](https://creativecommons.org/publicdomain/zero/1.0/). Para obter detalhes, consulte o [repositório de políticas do site](https://github.com/github/site-policy#license).

### [4. Política de Violação de Direitos Autorais e DMCA](#4-copyright-infringement-and-dmca-policy) ###

Se o Cliente for proprietário de direitos autorais e acreditar que o Conteúdo no Serviço viola os direitos autorais do Cliente, ele poderá notificar o GitHub de acordo com a [Política da Digital Millennium Copyright Act](/pt/site-policy/content-removal-policies/dmca-takedown-policy) por meio do [Formulário da DMCA](https://github.com/contact/dmca) ou por email [copyright@github.com](mailto:copyright@github.com).

### [5. Direitos de Propriedade Intelectual Reservados](#5-intellectual-property-rights-reserved) ###

Entre as Partes, o GitHub detém todos os direitos, títulos e interesses, incluindo todos os direitos de propriedade intelectual, sobre os Produtos. O GitHub reserva todos os direitos sobre os Produtos não expressamente concedidos ao Cliente sob este Contrato.

[G. Termos Adicionais do Produto GitHub](#g-github-additional-product-terms)
----------

Alguns recursos do Serviço podem estar sujeitos a termos adicionais conforme estabelecido nos [Termos Adicionais do Produto GitHub](/pt/site-policy/github-terms/github-terms-for-additional-products-and-features). Ao acessar ou usar esses recursos, o Cliente concorda com os Termos Adicionais do Produto GitHub.

[H. Licenças de Assinatura](#h-subscription-licenses)
----------

As Licenças de Assinatura são concedidas por Usuário e vários Usuários não podem usar a mesma Licença de Assinatura. O Cliente pode reatribuir uma Licença de Assinatura a um novo Usuário somente após noventa (90) dias a partir da última reatribuição dessa mesma Licença de Assinatura, a menos que a reatribuição seja devido a (i) falha ou perda permanente de hardware, (ii) rescisão do contrato de trabalho do Usuário ou contrato, ou (iii) realocação temporária de Licenças de Assinatura para cobrir a ausência de um Usuário. Quando o Cliente reatribui uma Licença de Assinatura de um Usuário para outro, o Cliente deve bloquear o acesso do antigo Usuário à Licença de Assinatura e às Organizações do Cliente.

[I. Afiliadas](#i-affiliates)
----------

As Afiliadas do Cliente estão autorizadas a usar os Produtos de acordo com este Contrato, desde que o Cliente permaneça totalmente responsável por seu acesso e uso dos Produtos.

[J. Pagamento](#j-payment)
----------

### [1. Preços; Taxas](#1-pricing-fees) ###

**Termos de pagamento** Nossos preços estão disponíveis em [github.com/pricing](https://github.com/pricing) (a menos que negociado de outra forma pelas partes e declarado em um Formulário de Pedido). O Cliente concorda em pagar as Taxas integralmente, antecipadamente, sem dedução ou compensação de qualquer tipo, em dólares americanos. O Cliente deve pagar as Taxas no prazo de trinta (30) dias a partir da data da fatura do GitHub. Os valores a pagar sob este Contrato não são reembolsáveis, exceto quando disposto de outra forma neste Contrato. Se o Cliente não pagar quaisquer Taxas em dia, o GitHub reserva-se o direito, além de tomar qualquer outra ação legal ou patrimonial, (i) cobrar juros sobre valores vencidos de 1,0% ao mês ou a taxa de juros mais alta permitida por lei, o que for menor, e cobrar todas as despesas de recuperação, e (ii) rescindir o Formulário de Pedido ou SOW aplicável. O cliente é o único responsável por todos os impostos, taxas, impostos e avaliações governamentais (exceto impostos baseados no lucro líquido do GitHub) que são impostos ou devidos em relação a este Contrato.

**Faturamento com base no uso** Alguns recursos do Serviço são cobrados com base no seu uso. Uma quantidade limitada desses recursos do Serviço pode ser incluída em seu plano por um período limitado sem custo adicional. Se você optar por adquirir recursos de Serviço pagos além da quantidade incluída em seu plano, você pagará por esses recursos de Serviço com base em seu uso real no mês anterior. O pagamento mensal dessas compras será cobrado periodicamente em atraso, desde que, para clientes faturados, os recursos pagos do Serviço sejam cobrados antecipadamente. Consulte os [Termos Adicionais do Produto do GitHub para obter detalhes](/pt/site-policy/github-terms/github-terms-for-additional-products-and-features).

### [2. Compra de Licenças de Assinatura Adicionais](#2-purchasing-additional-subscription-licenses) ###

O Cliente pode obter Licenças de Assinatura adicionais sob este Contrato enviando uma solicitação por meio do Serviço ou por meio de sua equipe de vendas. Se o Cliente adquirir as Licenças de Assinatura adicionais, o Cliente deverá pagar as Taxas atualmente aplicáveis para elas, rateadas pelo saldo do Prazo de Assinatura aplicável. Após a renovação das Licenças de Assinatura do Cliente para outro Período de Assinatura, o GitHub faturará todas as Licenças de Assinatura de uma só vez anualmente, a menos que especificado de outra forma em um Formulário de Pedido.

### [3. Autorização](#3-authorization) ###

O Cliente autoriza o GitHub a cobrar as Taxas no cartão de crédito cadastrado, na conta do PayPal ou em outros métodos de pagamento aprovados.

[K. Vigência; Rescisão; Suspensão](#k-term-termination-suspension)
----------

### [1. Vigência](#1-term) ###

Este Contrato começa na Data de Vigência e continuará em vigor até ser rescindido por uma Parte de acordo com esta Seção K.

### [2. Rescisão por Conveniência; Cancelamento de Conta](#2-termination-for-convenience-account-cancellation) ###

Qualquer uma das Partes pode rescindir um Formulário de Pedido (se aplicável) ou este Contrato, sem justa causa, mediante aviso prévio por escrito de pelo menos 30 (trinta) dias. Se o Cliente optar por rescindir um Formulário de Pedido ou Contrato, é responsabilidade do Cliente cancelar adequadamente sua conta no GitHub acessando Configurações na barra de navegação global na parte superior da tela. O GitHub não pode cancelar contas em resposta a uma solicitação por e-mail ou telefone.

### [3. Rescisão por Violação de Cláusulas Fundamentais](#3-termination-for-material-breach) ###

Qualquer uma das Partes pode rescindir este Contrato imediatamente mediante notificação se a outra Parte violar uma obrigação material sob este Contrato e não sanar a violação dentro de trinta (30) dias a partir da data de recebimento da notificação. O GitHub pode rescindir este Contrato se a Conta do Cliente tiver sido suspensa por mais de 90 dias.

### [4. Efeitos da Rescisão ou Término](#4-effect-of-termination) ###

* *Formulários de Pedidos.* Após a rescisão deste Contrato, o Cliente não poderá executar Formulários de Pedido adicionais (se aplicável); no entanto, este Contrato permanecerá em vigor pelo restante de quaisquer Formulários de Pedidos ativos. Quando um Formulário de Pedido termina ou expira, em relação a esse Formulário de Pedido: (i) a Vigência terminará imediatamente; (ii) quaisquer Licenças de Assinatura no Formulário de Pedido terminarão automaticamente, e o Cliente não terá mais o direito de usar o Serviço; (iii) se quaisquer Taxas forem devidas antes da rescisão, o Cliente deverá pagar essas Taxas imediatamente; (iv) cada Parte devolverá imediatamente (ou, se a outra parte solicitar, destruirá) todas as Informações Confidenciais pertencentes à outra, na medida permitida pelo Serviço. Não obstante o acima exposto, o GitHub fará um esforço razoável para fornecer ao Cliente uma cópia de seu Conteúdo de conta legal e não infrator mediante solicitação; desde que o Cliente faça essa solicitação dentro de 90 dias após a rescisão, suspensão ou downgrade.

* O GitHub reterá e usará as informações do Cliente conforme necessário para cumprir nossas obrigações legais, resolver disputas e fazer cumprir os contratos do GitHub, mas, salvo requisitos legais, o GitHub excluirá o perfil completo do Cliente e o Conteúdo de seus repositórios dentro de 90 dias após o término ou expiração (embora algumas informações podem permanecer em backups criptografados). Essas informações não poderão ser recuperadas após o cancelamento da conta do Cliente.

* O GitHub não excluirá o Conteúdo que o Cliente tenha contribuído para os repositórios de Usuários Externos ou que os Usuários Externos tenham bifurcado.

### [5. Suspensão](#5-suspension) ###

O GitHub tem o direito de suspender o acesso a todo ou parte do Serviço, incluindo a remoção de Conteúdo, a qualquer momento por violação deste Contrato ou para proteger a integridade, operabilidade e segurança do Serviço, com efeito imediato, com ou sem aviso prévio. A menos que seja proibido por lei ou processo legal ou para evitar danos iminentes ao Serviço ou a terceiros, o GitHub normalmente fornece um aviso na forma de um banner ou e-mail em ou antes de tal suspensão. O GitHub, a seu critério e de boa fé, adaptará qualquer suspensão conforme necessário para preservar a integridade, operabilidade e segurança do Serviço.

### [6. Subsistência](#6-survival) ###

Todas as disposições deste Contrato que, por sua natureza, devem sobreviver à rescisão sobreviverão à rescisão, incluindo, sem limitação, disposições de propriedade, isenções de garantia, indenização e limitações de responsabilidade.

[L. Comunicações com o GitHub](#l-communications-with-github)
----------

### [1. Comunicação Eletrônica Obrigatória](#1-electronic-communication-required) ###

Para fins contratuais, o Cliente (1) consente em receber comunicações em formato eletrônico através do endereço de e-mail que enviou ou através do Serviço; e (2) concorda que todos os Termos de Serviço, contratos, avisos, divulgações e outras comunicações que o GitHub fornece eletronicamente atendem a qualquer requisito legal que essas comunicações atenderiam se estivessem em papel. Esta seção não afeta os direitos irrenunciáveis do Cliente.

### [2. A notificação legal para o GitHub deve ser por escrito](#2-legal-notice-to-github-must-be-in-writing) ###

As comunicações feitas por e-mail ou sistema de mensagens do GitHub Support não constituirão notificação legal ao GitHub em qualquer situação em que a notificação ao GitHub seja exigida por contrato ou qualquer lei ou regulamento. A notificação legal para o GitHub deve ser por escrito e [entregue ao agente legal do GitHub](/pt/site-policy/other-site-policies/guidelines-for-legal-requests-of-user-data#submitting-requests).

[m. Garantia Limitada; Isenção de Responsabilidade](#m-limited-warranty-disclaimer)
----------

*Garantia Geral*. Cada Parte representa e garante à outra que tem o poder legal e autoridade para celebrar este Contrato, e que este Contrato e cada Formulário de Pedido e SOW são celebrados por um funcionário ou agente de tal Parte com toda a autoridade necessária para vincular tal Parte dos termos e condições deste Contrato.

*Garantia dos Serviços Profissionais.* Salvo disposição em contrário em uma SOW, o GitHub garante que quaisquer Serviços Profissionais executados sob este Contrato serão executados de maneira profissional e profissional por pessoal devidamente qualificado. A única obrigação do GitHub e o único recurso do Cliente para uma violação desta garantia será, a critério e às custas do GitHub: (i) reexecutar prontamente quaisquer Serviços Profissionais que não atendam a esta garantia ou, (ii) se a violação não puder ser sanada, rescindir a SOW e reembolsar as Taxas pré-pagas não usadas.

*Isenção de Responsabilidade do Serviço.* O GitHub fornece o serviço **“NO ESTADO EM QUE SE ENCONTRA”** e **“MEDIANTE DISPONIBILIDADE”** sem garantia de nenhuma natureza. Sem limitar isso, o GitHub se isenta expressamente de todas as garantias, sejam expressas, implícitas ou estatutárias, em relação ao Serviço, incluindo, sem limitação, qualquer garantia de comercialização, adequação a uma finalidade específica, título, segurança, precisão e não violação. O GitHub não garante que o Serviço atenderá aos requisitos do Cliente; que o Serviço será ininterrupto, oportuno, seguro ou livre de erros; que as informações fornecidas através do Serviço são precisas, confiáveis ou corretas; que quaisquer defeitos ou erros serão corrigidos; que o Serviço estará disponível em qualquer horário ou local específico; ou que o Serviço está livre de vírus ou outros componentes prejudiciais. O GitHub não será responsável por qualquer risco de perda resultante do download e/ou uso do Cliente de arquivos, informações, Conteúdo ou outro material obtido do Serviço.

*Isenção de Responsabilidade de Visualizações Beta.* O Cliente pode optar por usar as Pré-visualizações Beta a seu exclusivo critério. As Pré-visualizações Beta podem não ser suportadas e podem ser alteradas a qualquer momento sem aviso prévio. As Pré-visualizações Beta podem não ser tão confiáveis ou disponíveis quanto o Serviço. As Pré-visualizações Beta não estão sujeitas às mesmas medidas de segurança e auditoria às quais o Serviço esteve e está sujeito. O GitHub não terá nenhuma responsabilidade decorrente ou em conexão com as Beta Previews. **O Cliente usa as Visualizações Beta por sua conta e risco.**

[N. Limitações de Responsabilidade](#n-limitations-of-liability)
----------

***Danos Indiretos.* Na extensão máxima permitida pela lei aplicável, em hipótese alguma qualquer das partes será responsável perante a outra ou qualquer terceiro por quaisquer danos indiretos, especiais, incidentais, punitivos ou consequenciais (inclusive por lucros cessantes, perda de receita ou dados) nem pelo custo de obtenção de produtos substitutos decorrentes ou relacionados a este Contrato, independentemente da causa e de tal responsabilidade decorrer de qualquer requerimento judicial ou extrajudicial baseado em contrato, garantia, ato ilícito extracontratual (incluindo negligência), responsabilidade objetiva ou de outra forma e se uma parte foi avisada ou não da possibilidade de tais danos.**

***Limitação de Responsabilidade Total.* Na extensão máxima permitida pela lei aplicável, em hipótese alguma, a responsabilidade cumulativa total de qualquer uma das partes sob este Contrato por todas as causas de pedir e todas as teorias de responsabilidade excederá as Taxas realmente pagas pelo Cliente ao GitHub durante os 12 meses anteriores ao requerimento judicial ou extrajudicial que deu origem a tal responsabilidade. Para produtos e serviços (incluindo o uso dos Produtos) fornecidos gratuitamente, a responsabilidade do GitHub é limitada a danos diretos de até US$ 5.000,00. Para Visualizações Beta, a responsabilidade do GitHub é limitada a danos diretos de até US$ 500,00.**

***Exclusões.* As exclusões e limitações estabelecidas nesta Seção N não se aplicarão à responsabilidade decorrente de (1) violação de uma Parte de suas obrigações de confidencialidade previstas na Seção P (exceto por toda responsabilidade relacionada ao Conteúdo (excluindo o Conteúdo do GitHub), que permanecerá sujeita às limitações e exclusões acima) ou (2) obrigações de defesa de uma Parte na Seção O.**

[O. Defesa em Requerimentos Judiciais ou Extrajudiciais; Quitação](#o-defense-of-claims-release)
----------

As Partes defenderão a outra contra requerimentos judiciais ou extrajudiciais de terceiros, na medida estabelecida na Seção O, e pagarão o valor de qualquer decisão judicial desfavorável transitada em julgado resultante ou acordo aprovado, mas somente se a Parte acusada for prontamente notificada por escrito sobre o requerimento e tenha o direito de controlar a defesa e eventual acordo. A Parte que está sendo defendida deverá fornecer à Parte acusada toda a assistência, as informações e o poder solicitados. A Parte defensora reembolsará a outra Parte pelas despesas razoáveis incorridas na prestação de assistência e não fará acordos ou quaisquer admissões em relação a uma reclamação de terceiros sem o consentimento prévio por escrito da outra Parte, para não ser injustificadamente retido ou atrasado. A Seção O descreve as medidas exclusivas e a responsabilidade integral das Partes em relação a esses requerimentos judiciais ou extrajudiciais.

### [1. Pelo GitHub](#1-by-github) ###

O GitHub defenderá o Cliente contra qualquer reclamação apresentada por um terceiro não afiliado na medida em que alegue que o uso autorizado do Serviço pelo Cliente infringe direitos autorais, patente ou marca registrada ou se apropria indevidamente de um segredo comercial de um terceiro não afiliado. Se o GitHub for incapaz de resolver um requerimento judicial ou extrajudicial dessa natureza de acordo com termos comercialmente razoáveis, ele poderá, a seu critério: (a) modificar, reparar ou substituir o Serviço (conforme aplicável); ou (b) encerrar a assinatura do Cliente e reembolsar quaisquer taxas de assinatura pré-pagas e não usadas. O GitHub não terá nenhuma obrigação segundo a Seção O.1 por qualquer requerimento judicial ou extrajudicial decorrente de: (i) modificação do Serviço, ou combinação, operação ou uso do Serviço com equipamentos, dispositivos, softwares, sistemas ou dados, exceto conforme expressamente autorizado por este Contrato (incluindo a Documentação); (ii) o Cliente não parar de usar o Serviço após receber uma notificação para fazê-lo; (iii) obrigações do Cliente nos termos da Seção O.2; (iv) produtos ou serviços (incluindo o uso do Serviço) fornecidos pelo GitHub gratuitamente; ou (v) acesso ou uso de Visualizações Beta. Para fins de obrigação do GitHub sob esta Seção O.1, o Serviço inclui componentes de código aberto incorporados pelo GitHub nele.

### [2. Pelo Cliente](#2-by-customer) ###

O Cliente defenderá o GitHub contra qualquer requerimento judicial ou extrajudicial apresentado por um terceiro não afiliado decorrente de: (i) Conteúdo do Cliente que o Cliente carrega no Serviço; (ii) violação deste Contrato por parte do Cliente, incluindo violação de confidencialidade pelo Cliente ou violação da Seção C; ou (iii) qualquer equipamento, dispositivo, software, sistema ou dados da marca de terceiros que o Cliente combine, opere ou use com o Serviço.

### [3. Controvérsias com Outros Usuários](#3-disputes-with-other-users) ###

Se o Cliente tiver uma disputa com um ou mais Usuários, o Cliente isentará o GitHub de todas as reivindicações, demandas e danos (reais e consequentes) de qualquer tipo e natureza, conhecidos e desconhecidos, decorrentes ou de alguma forma relacionados a tais disputas.

[P. Confidencialidade](#p-confidentiality)
----------

Nenhuma das Partes usará as Informações Confidenciais da outra Parte, exceto conforme permitido neste Contrato. Cada Parte concorda em manter em sigilo e proteger as Informações Confidenciais da outra Parte usando pelo menos o mesmo grau de cuidado que usa para suas próprias informações de natureza semelhante, mas em qualquer caso pelo menos um grau razoável de cuidado. Cada Parte concorda em tomar todas as precauções razoáveis para evitar qualquer divulgação não autorizada das Informações Confidenciais da outra Parte, incluindo, sem limitação, a divulgação de tais Informações Confidenciais apenas a seus Representantes que (i) tenham necessidade de conhecer tais informações, (ii) sejam partes a acordos apropriados suficientes para cumprir esta Seção P, e (iii) sejam informados das restrições de uso e divulgação estabelecidas nesta Seção P. Cada Parte é responsável por todos os atos e omissões de seus Representantes. As obrigações anteriores não restringirão nenhuma das Partes de divulgar Informações Confidenciais da outra Parte de acordo com a ordem ou exigência de um tribunal, agência administrativa ou outro órgão governamental, *desde que* a Parte obrigada a fazer tal divulgação dê uma notificação razoável à outra Parte para permitir que tal Parte conteste tal ordem ou exigência, a menos que tal notificação seja proibida por lei. As restrições estabelecidas nesta Seção P sobreviverão à rescisão ou expiração deste Contrato.

[P. Serviços Profissionais](#q-professional-services)
----------

Mediante solicitação de Serviços Profissionais do Cliente, o GitHub fornecerá uma SOW detalhando tais Serviços Profissionais. O GitHub executará os Serviços Profissionais descritos em cada SOW. O GitHub controlará a maneira e os meios pelos quais os Serviços Profissionais são executados e reserva para si o direito de determinar o pessoal designado. O GitHub pode usar terceiros para realizar os Serviços Profissionais, desde que o GitHub permaneça responsável por seus atos e omissões. O Cliente reconhece e concorda que o GitHub retém todos os direitos, títulos e interesses em qualquer coisa usada ou desenvolvida em conexão com a execução dos Serviços Profissionais, incluindo software, ferramentas, especificações, ideias, conceitos, invenções, processos, técnicas e know-how. Na medida em que o GitHub entrega qualquer coisa ao Cliente durante a execução dos Serviços Profissionais, o GitHub concede ao Cliente uma licença não exclusiva, intransferível, mundial, isenta de royalties e de prazo limitado para usar esses produtos durante a vigência deste Contrato, exclusivamente em em conjunto com o uso do Serviço pelo Cliente.

[R. Alterações no Serviço ou Termos](#r-changes-to-the-service-or-terms)
----------

O GitHub reserva-se o direito, a seu exclusivo critério, de alterar este Contrato a qualquer momento e atualizará este Contrato no caso de tais alterações. O GitHub notificará o Cliente sobre alterações materiais neste Contrato, como aumentos de preços, pelo menos 30 dias antes da alteração entrar em vigor, publicando um aviso no Serviço ou enviando um e-mail para o endereço de e-mail principal especificado em sua conta do GitHub. O uso continuado do Serviço pelo Cliente após esses 30 dias constitui concordância com essas revisões deste Contrato. Para quaisquer outras modificações, o uso continuado do Serviço pelo Cliente constitui concordância com nossas revisões deste Contrato. O Cliente pode visualizar todas as alterações feitas neste Contrato no repositório de [Política do Site](https://github.com/github/site-policy).

O GitHub altera o serviço por meio de atualizações e adição de novos recursos. Não obstante o acima exposto, o GitHub reserva-se o direito de, a qualquer momento, modificar ou descontinuar, temporária ou permanentemente, o Serviço (ou qualquer parte dele) com ou sem aviso prévio.

[S. Suporte](#s-support)
----------

O GitHub fornecerá suporte técnico padrão para o Serviço sem custo adicional vinte e quatro (24) horas por dia, cinco (5) dias por semana, excluindo fins de semana e feriados nacionais dos EUA. O suporte padrão é oferecido apenas por meio de tickets baseados na web por meio do suporte do GitHub, e as solicitações de suporte devem ser iniciadas de um usuário com o qual a equipe de suporte do GitHub pode interagir. O GitHub pode fornecer Suporte premium (sujeito aos termos de [Suporte Premium do GitHub para Enterprise Cloud](/pt/support/learning-about-github-support/about-github-premium-support)) ou Suporte técnico dedicado para o Serviço no nível de Suporte, Taxas e Vigência de Assinatura especificados em um Formulário de Pedido ou SOW.

[T. Disposições Gerais](#t-miscellaneous)
----------

### [1. Lei Aplicável](#1-governing-law) ###

Se o escritório principal do Cliente estiver nas Américas, este Contrato será regido e interpretado de acordo com as leis do Estado da Califórnia, sem dar efeito aos princípios de conflito de leis, qualquer ação legal ou processo decorrente deste Contrato será trazidos exclusivamente aos tribunais federais ou estaduais localizados no Distrito Norte da Califórnia, e as Partes concordam com a jurisdição pessoal e o local. Se o escritório principal do Cliente estiver fora das Américas, este Contrato será regido pelas leis da Irlanda, qualquer ação legal ou processo decorrente deste Contrato será ajuizado exclusivamente nos tribunais localizados em Dublin, e as Partes consentem com a jurisdição e foro pessoais lá no. As Partes concordam expressamente que a Convenção das Nações Unidas sobre Contratos para a Venda Internacional de Mercadorias e a Lei Uniforme de Transações de Informações por Computador não se aplicarão a este Contrato. Não obstante qualquer disposição em contrário no acima exposto, o GitHub pode apresentar um pedido de reparação equitativa em qualquer tribunal com jurisdição adequada.

### [2. Feedback](#2-feedback) ###

O Cliente pode fornecer Feedback ao GitHub sobre os Produtos. O feedback é voluntário e não é uma Informação Confidencial do Cliente, mesmo que designado como tal. O GitHub pode exercer e explorar totalmente esse Feedback com a finalidade de (i) melhorar a operação, funcionalidade e uso das ofertas de produtos existentes e futuras do GitHub e comercializar tais ofertas; e (ii) publicar estatísticas agregadas sobre a qualidade dos Produtos, desde que nenhum dado em tal publicação seja usado para identificar especificamente o Cliente, seus funcionários ou o código de software proprietário do Cliente.

### [3. Impossibilidade de Cessão](#3-non-assignability) ###

Nenhuma das Partes pode ceder ou transferir este Contrato, no todo ou em parte, sem o consentimento prévio por escrito da outra Parte, tal consentimento não deve ser retido injustificadamente, e qualquer tentativa de fazê-lo será nula e sem efeito, exceto que o GitHub pode atribuir este Contrato em sua totalidade, mediante notificação à outra parte, mas sem o consentimento da outra Parte, em conexão com uma fusão, aquisição, reorganização societária ou venda de todos ou substancialmente todos os negócios ou ativos da parte cedente.

### [4. Renúncia](#4-waiver) ###

As obrigações de uma Parte sob este Contrato só podem ser renunciadas por escrito e assinado por um representante autorizado da outra Parte. Nenhuma falha ou atraso por uma Parte deste Contrato no exercício de qualquer direito aqui contido funcionará como uma renúncia do mesmo, nem qualquer exercício único ou parcial impedirá qualquer outro ou posterior exercício ou o exercício de qualquer direito nos termos da lei ou da equidade.

### [5. Independência das cláusulas](#5-severability) ###

Se qualquer disposição deste Contrato for considerada ilegal, inválida ou inexequível por um tribunal de jurisdição competente, as Partes modificarão ou reformarão este Contrato para dar o máximo de efeito possível a essa disposição. Qualquer disposição que não possa ser modificada ou reformada dessa forma será considerada excluída e as demais disposições deste Contrato continuarão em pleno vigor e efeito.

### [6. Alterações; Acordo Integral; Ordem de Precedência](#6-amendments-complete-agreement-order-of-precedence) ###

Este Contrato só pode ser modificado por uma emenda por escrito assinada por um representante autorizado do GitHub ou pelo GitHub publicando uma versão revisada de acordo com a Seção R. Este Contrato representa o acordo completo e exclusivo entre as Partes. Este Contrato substitui qualquer proposta ou contrato prévio, oral ou escrito, e quaisquer outras comunicações entre as Partes relacionadas ao objeto destes termos, incluindo quaisquer contratos de confidencialidade ou não divulgação. No caso de qualquer conflito entre os termos deste Contrato e qualquer Formulário de Pedido ou SOW, os termos do Formulário de Pedido ou SOW prevalecerão apenas em relação a esse Formulário de Pedido ou SOW.

### [7. Publicidade](#7-publicity) ###

Se o Cliente exibir publicamente o nome de sua empresa ou organização em sua conta ou exibir publicamente suas marcas registradas ou logotipos em sua página de perfil, o Cliente permitirá que o GitHub use o nome de sua empresa ou organização para identificar o Cliente como um cliente do GitHub em materiais promocionais. O cliente pode revogar essa permissão ocultando o nome de sua empresa ou organização da exibição pública e notificando o GitHub por escrito para parar de usar o nome de sua organização em materiais promocionais. No entanto, o GitHub não terá obrigação de remover ou cancelar qualquer uso ou distribuição anterior dos materiais promocionais.

### [8. Força maior](#8-force-majeure) ###

O GitHub será isento de responsabilidade na medida em que não puder cumprir qualquer obrigação sob este Contrato devido a causas extraordinárias além de seu controle razoável, incluindo casos fortuitos, desastres naturais, greves, bloqueios, tumultos, atos de guerra, epidemias ou falhas de energia, telecomunicações ou rede.

### [9. Prestadores de Serviços Independentes](#9-independent-contractors) ###

Cada Parte é um contratante independente com relação ao objeto deste Contrato. Nada contido neste Contrato será considerado ou interpretado de qualquer forma para criar uma associação legal, parceria, joint venture, emprego, agência, fiduciário ou outro relacionamento semelhante entre as Partes, e nenhuma das Partes pode vincular a outra contratualmente.

### [10. Dúvidas](#10-questions) ###

Dúvidas sobre os Termos de Serviço? [Entre em contato conosco](https://github.com/contact/).
