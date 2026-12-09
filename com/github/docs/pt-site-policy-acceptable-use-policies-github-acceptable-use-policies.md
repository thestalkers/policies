Políticas de uso aceitável do GitHub - Documentos do GitHub(function(){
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
3. [Políticas de Uso Aceitável](/pt/site-policy/acceptable-use-policies)
4. Políticas de uso aceitável do GitHub

[Site policy](/pt/site-policy)
----------

Neste artigo

Políticas de uso aceitável do GitHub
==========

Copiar Markdown

Copiar MarkdownPode ser usado com qualquer LLM[Exibir como Markdown (abre na nova guia)Abrir página em outra guia](/api/article/body?pathname=/pt/site-policy/acceptable-use-policies/github-acceptable-use-policies)[Pergunte ao Copilot (abre na nova guia)Abra diretamente no Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fpt%2Fsite-policy%2Facceptable-use-policies%2Fgithub-acceptable-use-policies.md)

Neste artigo
----------

* [1. Conformidade com Leis e Regulamentos](#1-compliance-with-laws-and-regulations)

* [2. Segurança do usuário](#2-user-safety)

* [3. Propriedade intelectual, autenticidade e informações privadas](#3-intellectual-property-authenticity-and-private-information)

* [4. Spam e atividade inautêntica no GitHub](#4-spam-and-inauthentic-activity-on-github)

* [5. Acesso e segurança do site](#5-site-access-and-safety)

* [6. Limites de uso de serviços](#6-services-usage-limits)

* [7. Restrições de uso de informações](#7-information-usage-restrictions)

* [8. Privacidade](#8-privacy)

* [9. Uso excessivo de largura de banda](#9-excessive-service-use)

* [10. Publicidade no GitHub](#10-advertising-on-github)

* [11. Proteção do usuário](#11-user-protection)

**Versão curta:***Hospedamos uma ampla variedade de projetos colaborativos do mundo todo, e essa colaboração só funciona quando nossos usuários são capazes de trabalhar juntos de boa-fé. Ao usar o Serviço, você deve cumprir nossas Políticas de Uso Aceitável, que incluem algumas restrições de conteúdo e conduta no GitHub relacionadas à segurança do usuário, propriedade intelectual, privacidade, autenticidade e outras limitações. Resumindo, sejam excelentes uns com os outros.*

Os termos em maiúsculas usados, mas não definidos nestas Políticas de Uso Aceitável, têm os significados atribuídos a eles em seu contrato principal conosco — os [Termos de Serviço do GitHub](/pt/site-policy/github-terms/github-terms-of-service) ou o Contrato de Cliente do GitHub, ou os [Termos de Serviço Corporativos do GitHub](/pt/site-policy/github-terms/github-corporate-terms-of-service) ou outro contrato herdado do GitHub, ou um contrato de licenciamento por volume da Microsoft. Para clientes sujeitos aos Termos de Serviços Corporativos herdados, "você" e "seu" referem-se a "Cliente" ou "Usuários". "Nós", "nos" e "nosso" referem-se ao "GitHub".

[1. Conformidade com Leis e Regulamentos](#1-compliance-with-laws-and-regulations)
----------

Você é responsável por usar o Serviço em conformidade com todas as leis e regulamentos aplicáveis e todas as nossas Políticas de Uso Aceitável. Essas políticas podem ser atualizadas de tempos em tempos e são fornecidas abaixo.

[2. Segurança do usuário](#2-user-safety)
----------

Não permitimos conteúdo ou atividade no GitHub que:

* é ilegal ou promove atividades ilegais;

* seja [sexualmente obsceno](/pt/site-policy/acceptable-use-policies/github-sexually-obscene-content) ou relacionado à exploração ou abuso sexual, inclusive de menores;

* Seja calunioso, difamatório ou fraudulento;

* seja [discriminatório ou abusivo](/pt/site-policy/acceptable-use-policies/github-hate-speech-and-discrimination) para qualquer indivíduo ou grupo;

* sejam [informações falsas, imprecisas ou intencionalmente enganosas](/pt/site-policy/acceptable-use-policies/github-misinformation-and-disinformation) e que provavelmente afetem negativamente o interesse público (incluindo saúde, segurança, integridade eleitoral e participação cívica);

* [cometa assédio ou abuso](/pt/site-policy/acceptable-use-policies/github-bullying-and-harassment) de outro indivíduo ou grupo, incluindo nossos funcionários, executivos e agentes ou outros usuários;

* [seja uma ameaça ou incite a violência](/pt/site-policy/acceptable-use-policies/github-threats-of-violence-and-gratuitously-violent-content) em relação a um indivíduo ou grupo, especialmente com base em quem eles são;

* [retrate ou enalteça gratuitamente a violência](/pt/site-policy/acceptable-use-policies/github-threats-of-violence-and-gratuitously-violent-content), incluindo imagens violentas; ou

* seja irrelevante ou interaja com os recursos da plataforma de uma forma que [interrompa, significativa ou repetidamente, a experiência de outros usuários](/pt/site-policy/acceptable-use-policies/github-disrupting-the-experience-of-other-users).

[3. Propriedade intelectual, autenticidade e informações privadas](#3-intellectual-property-authenticity-and-private-information)
----------

Não permitimos conteúdo ou atividade no GitHub que:

* Infrinja qualquer direito de propriedade de qualquer parte, incluindo patente, marca registrada, segredo comercial, direitos autorais, direito de publicidade ou outro direito;

* Compartilha ilegalmente chaves de licenciamento de produto não autorizadas, software para gerar chaves de licenciamento de produto não autorizadas ou software para ignorar verificações de chaves de licenciamento de produto, incluindo extensão de uma licença gratuita além do período de avaliação;

* [personifique qualquer pessoa ou entidade](/pt/site-policy/acceptable-use-policies/github-impersonation), incluindo qualquer um de nossos funcionários ou representantes, inclusive por meio de falsa associação com o GitHub ou por falsidade ideológica de sua identidade ou do propósito do site; ou

* [viole a privacidade de qualquer terceiro](/pt/site-policy/acceptable-use-policies/github-doxxing-and-invasion-of-privacy), como postar informações pessoais de outra pessoa sem consentimento.

[4. Spam e atividade inautêntica no GitHub](#4-spam-and-inauthentic-activity-on-github)
----------

Não permitimos conteúdo ou atividade no GitHub que seja:

* Atividade em massa excessiva automatizada e atividade inautêntica coordenada, como
  * spam
  * Mineração de criptomoedas;

* Distribuição em massa de promoções e publicidade proibidas pelos termos e políticas do GitHub;
* Interações inautênticas, como contas falsas e atividades inautênticas automatizadas;
* Abuso de classificação, como estrelar ou seguir automaticamente;
* Criação ou participação em mercados secundários para fins de proliferação de atividade inautêntica;
* Usar o GitHub como plataforma para propagação de abuso em outras plataformas;
* Phishing ou tentativa de phishing; ou
* uso de nossos servidores para qualquer forma de atividade em massa automatizada excessiva, para sobrecarregar indevidamente nossos servidores por meios automatizados ou retransmitir qualquer forma de publicidade ou pedido não solicitado por meio de nossos servidores, como esquemas de enriquecimento rápido;
* incentivo (ou incentive o engajamento não autêntico) por prêmios como airdrops de criptomoedas, tokens, créditos, presentes ou outros brindes.

[5. Acesso e segurança do site](#5-site-access-and-safety)
----------

Não permitimos conteúdo ou atividade no GitHub que:

* apoie diretamente um [ataque ativo ilegal ou campanhas de malware](/pt/site-policy/acceptable-use-policies/github-active-malware-or-exploits) que causem danos técnicos – como usar nossa plataforma para entregar executáveis maliciosos ou como infraestrutura de ataque, por exemplo, organizando ataques de negação de serviço ou gerenciando servidores de comando e controle – sem propósito de uso duplo implícito ou explícito antes da ocorrência do abuso; ou
* Usa nossos servidores para interromper ou tentar interromper, ou obter ou tentar obter acesso não autorizado a qualquer serviço, dispositivo, dados, conta ou rede. Observe que as atividades permitidas em programas de recompensas por bugs, como o [programa GitHub Bug Bounty](https://bounty.github.com), não são consideradas “não autorizadas”, mas devem afetar apenas a organização cujo programa de recompensas por bugs autorizou a atividade.

[6. Limites de uso de serviços](#6-services-usage-limits)
----------

Você não reproduzirá, duplicará, copiará, venderá, revenderá ou explorará qualquer parte do Serviço, uso do Serviço ou acesso ao Serviço sem nossa permissão expressa por escrito.

[7. Restrições de uso de informações](#7-information-usage-restrictions)
----------

Você pode usar informações de nosso Serviço pelos seguintes motivos, independentemente de as informações terem sido raspadas, coletadas por meio de nossa API ou obtidas de outra forma:

* Os pesquisadores podem usar informações públicas e não pessoais do Serviço para fins de pesquisa somente se as publicações resultantes dessa pesquisa forem de [acesso livre](https://en.wikipedia.org/wiki/Open_access).
* Os arquivistas podem usar informações públicas do Serviço para fins de arquivamento.

Raspagem refere-se à extração de informações do nosso Serviço por meio de um processo automatizado, como um bot ou webcrawler. A raspagem não se refere à coleta de informações por meio de nossa API. Consulte a Seção H dos nossos [Termos de Serviço](/pt/site-policy/github-terms/github-terms-of-service#h-api-terms) para nossos Termos de API.

Você não pode usar informações do Serviço (extraídas, coletadas por meio de nossa API ou obtidas de outra forma) para fins de spam, inclusive para envio de emails não solicitados a usuários ou para venda de informações pessoais, como para recrutadores, headhunters e quadros de empregos.

O uso que você faz das informações do Serviço deve estar em conformidade com a [Política de Privacidade do GitHub](/pt/site-policy/privacy-policies/github-general-privacy-statement).

[8. Privacidade](#8-privacy)
----------

O uso indevido de informações pessoais é proibido.

Qualquer pessoa, entidade ou serviço que coleta dados do Serviço deve cumprir a [Política de Privacidade do GitHub](/pt/site-policy/privacy-policies/github-general-privacy-statement), especialmente no que diz respeito à coleta de informações pessoais. Se você coletar quaisquer informações pessoais do Serviço, você concorda que só usará essas informações pessoais para a finalidade para a qual o Usuário as autorizou. Você concorda que protegerá razoavelmente quaisquer informações pessoais que tenha coletado do Serviço e responderá prontamente a reclamações, solicitações de remoção e solicitações para "não entrar em contato" feitas por nós ou por outros usuários.

[9. Uso excessivo de largura de banda](#9-excessive-service-use)
----------

As limitações de largura de banda do Serviço variam de acordo com os recursos que você usa. Se determinarmos que seu uso de largura de banda é significativamente excessivo em relação a outros usuários de recursos semelhantes, nos reservamos o direito de suspender sua conta, limitar sua hospedagem de arquivos ou limitar sua atividade até que você possa reduzir seu consumo de largura de banda. Também nos reservamos o direito - após fornecer aviso prévio - de excluir repositórios que determinamos estar sobrecarregando indevidamente nossa infraestrutura. Para obter orientação sobre o uso aceitável do armazenamento de objetos em repositórios, confira [Sobre arquivos grandes no GitHub](/pt/repositories/working-with-files/managing-large-files/about-large-files-on-github). Para obter mais detalhes sobre as limitações de largura de banda de recursos específicos, consulte os [Termos Adicionais do Produto GitHub](/pt/site-policy/github-terms/github-terms-for-additional-products-and-features).

[10. Publicidade no GitHub](#10-advertising-on-github)
----------

**Versão curta:***Geralmente, não proibimos o uso do GitHub para publicidade. No entanto, esperamos que nossos usuários sigam determinadas limitações para que o GitHub não se torne um paraíso de spam. Ninguém quer isso.*

Embora entendamos que você pode querer promover seu Conteúdo publicando nomes ou logotipos de apoiadores em sua Conta, o foco principal do Conteúdo postado em ou por meio de sua Conta no Serviço não deve ser publicidade ou marketing promocional. Isso inclui Conteúdo postado em ou através de Páginas, Pacotes, repositórios e todas as outras partes do Serviço. Você pode incluir imagens estáticas, links e texto promocional nos documentos README ou nas seções de descrição do projeto associados à sua conta, mas eles devem estar relacionados ao projeto que você está hospedando no GitHub. Você não pode anunciar nas contas de outros usuários, como publicar conteúdo monetizado ou em massa excessivo em problemas.

Você não pode promover nem distribuir conteúdo ou atividade que seja ilegal ou de outra forma proibida pelos [Termos de Serviço](/pt/site-policy/github-terms/github-terms-of-service) ou pelas [Políticas de Uso Aceitável](/pt/site-policy/acceptable-use-policies/github-acceptable-use-policies), incluindo atividade em massa automatizada excessiva (por exemplo, spam), esquemas de enriquecimento rápido e declarações falsas ou enganosas relacionadas à sua promoção.

Se você decidir publicar qualquer material promocional em sua conta, você é o único responsável por cumprir todas as leis e regulamentos aplicáveis, incluindo, sem limitação, as Diretrizes sobre endossos e depoimentos da Comissão Federal de Comércio dos EUA. Reservamo-nos o direito de remover quaisquer materiais promocionais ou anúncios que, a nosso critério, violem quaisquer termos ou políticas do GitHub.

[11. Proteção do usuário](#11-user-protection)
----------

Você não deve se envolver em atividades que prejudiquem significativamente outros usuários.

Interpretaremos nossas políticas e resolveremos disputas em favor da proteção dos usuários como um todo.

---

**Imposição.** O GitHub tem o livre arbítrio para [tomar uma atitude](/pt/site-policy/github-terms/github-community-guidelines#what-happens-if-someone-violates-githubs-policies) em resposta a uma violação dessas políticas, incluindo suspensão de conta, [encerramento da conta](/pt/site-policy/github-terms/github-terms-of-service#3-github-may-terminate) ou [remoção](/pt/site-policy/github-terms/github-terms-of-service#2-github-may-remove-content) de conteúdo. Consulte também as [Diretrizes da Comunidade](/pt/site-policy/github-terms/github-community-guidelines) para ver as ações que você pode tomar se algo ou alguém o ofender.

**Restabelecimento e recurso.** Se o conteúdo ou a conta foi desativado ou restrito e você busca o restabelecimento ou deseja contestar, consulte a [Página de Recurso e Reposição](/pt/site-policy/acceptable-use-policies/github-appeal-and-reinstatement) para obter informações sobre o processo e use o [Formulário de Recurso e Restabelecimento](https://support.github.com/contact/reinstatement) para enviar uma solicitação.
