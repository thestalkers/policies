Termos e condições de aplicativos de código aberto do GitHub - Documentos do GitHub(function(){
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
4. Termos e condições de aplicativos de código aberto do GitHub

[Site policy](/pt/site-policy)
----------

Neste artigo

Termos e condições de aplicativos de código aberto do GitHub
==========

Copiar Markdown

Copiar MarkdownPode ser usado com qualquer LLM[Exibir como Markdown (abre na nova guia)Abrir página em outra guia](/api/article/body?pathname=/pt/site-policy/github-terms/github-open-source-applications-terms-and-conditions)[Pergunte ao Copilot (abre na nova guia)Abra diretamente no Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fpt%2Fsite-policy%2Fgithub-terms%2Fgithub-open-source-applications-terms-and-conditions.md)

Neste artigo
----------

* [Conectando-se ao GitHub](#connecting-to-github)

* [Licenças e avisos de código aberto](#open-source-licenses-and-notices)

* [Logos do GitHub](#githubs-logos)

* [Privacidade](#privacy)

* [Serviços Adicionais](#additional-services)

* [Miscelânea](#miscellanea)

Estes Termos e Condições dos Aplicativos de Código Aberto do GitHub ("Termos do Aplicativo") são um acordo legal entre você (como indivíduo ou em nome de uma entidade) e a GitHub, Inc. em relação ao uso dos aplicativos do GitHub, como GitHub Desktop™ e documentação associada ("Software"). Estes Termos de Aplicação aplicam-se à versão de código executável do Software. O código-fonte do Software está disponível separadamente e gratuitamente sob contratos de licença de software de código aberto. Se você não concordar com todos os termos destes Termos de Aplicativo, não baixe, instale, use ou copie o Software.

[Conectando-se ao GitHub](#connecting-to-github)
----------

Se você configurar o Software para funcionar com uma ou mais contas no site GitHub.com ou com uma implantação do GitHub Enterprise Server, o uso que você fizer do Software também será regido pelos Termos de Serviço do site GitHub.com aplicáveis e/ou pelo contrato de licença aplicável à sua implantação do GitHub Enterprise Server (“Termos do GitHub”).

Qualquer uso do Software que viole os Termos aplicáveis do GitHub também será uma violação destes Termos do aplicativo.

[Licenças e avisos de código aberto](#open-source-licenses-and-notices)
----------

A licença de código aberto para o Software está incluída na documentação "Avisos de código aberto" que acompanha o Software. Essa documentação também inclui cópias de todas as licenças de código aberto aplicáveis.

Na medida em que os termos das licenças aplicáveis aos componentes de software livre exigem que o GitHub faça uma oferta para fornecer o código-fonte em conexão com o Software, tal oferta é feita, e você poderá exercê-la entrando em contato com o GitHub: <https://github.com/contact>

Salvo acordo em contrário por escrito com o GitHub, seu contrato com o GitHub sempre incluirá, no mínimo, estes Termos do aplicativo. As licenças de software de código aberto para o código-fonte do Software constituem acordos escritos separados. Na medida limitada em que as licenças de software de código aberto substituem expressamente estes Termos de Aplicativo, as licenças de código aberto regem seu contrato com o GitHub para o uso do Software ou de componentes específicos incluídos do Software.

[Logos do GitHub](#githubs-logos)
----------

A concessão de licença incluída com o Software não é para as marcas registradas do GitHub, que incluem os designs do logotipo do Software. O GitHub reserva todos os direitos de marca registrada e direitos autorais em e para todas as marcas registradas do GitHub. Os logotipos do GitHub incluem, por exemplo, os designs estilizados que incluem "logo" no título do arquivo na pasta "logos".

Os nomes GitHub, GitHub Desktop, GitHub for Mac, GitHub for Windows, o Octocat e os logotipos e/ou nomes estilizados relacionados ao GitHub são marcas registradas do GitHub. Você concorda em não exibir nem usar essas marcas registradas de nenhuma maneira sem a permissão prévia por escrito do GitHub, exceto conforme permitido pela Política de Uso e Logotipos do GitHub: <https://github.com/logos>.

[Privacidade](#privacy)
----------

O Software pode coletar minhas informações pessoais. Você pode controlar quais informações o Software coleta no painel de configurações. Se o Software coletar informações pessoais em nome do GitHub, o GitHub processará essas informações de acordo com a [Política de Privacidade do GitHub](/pt/site-policy/privacy-policies/github-general-privacy-statement).

[Serviços Adicionais](#additional-services)
----------

**Serviços de Atualização Automática**

O Software pode incluir um serviço de atualização automática ("Serviço"). Se você optar por usar o Serviço ou baixar o Software que habilita automaticamente o Serviço, o GitHub atualizará automaticamente o Software quando uma nova versão estiver disponível.

**Isenções e Limitações de Responsabilidade**

O SERVIÇO É FORNECIDO "COMO ESTÁ", E NENHUMA GARANTIA, EXPRESSA OU IMPLÍCITA, É DADA. SEU USO DO SERVIÇO É POR SUA CONTA E RISCO. O GitHub não garante que (i) o Serviço atenderá aos seus requisitos específicos; (ii) o Serviço é totalmente compatível com qualquer plataforma específica; (iii) seu uso do Serviço será ininterrupto, oportuno, seguro ou livre de erros; (iv) os resultados que podem ser obtidos com o uso do Serviço serão precisos ou confiáveis; (v) a qualidade de quaisquer produtos, serviços, informações ou outros materiais adquiridos ou obtidos por você por meio do Serviço atenderá às suas expectativas; ou (vi) quaisquer erros no Serviço serão corrigidos.

VOCÊ COMPREENDE E CONCORDA EXPRESSAMENTE QUE O GITHUB NÃO SERÁ RESPONSÁVEL POR QUAISQUER DANOS DIRETOS, INDIRETOS, INCIDENTAIS, ESPECIAIS, CONSEQUENCIAIS OU EXEMPLARES, INCLUINDO, MAS NÃO SE LIMITANDO A, DANOS POR LUCROS CESSANTES, DANOS POR PERDA DE FUNDO DE COMÉRCIO, USO, DADOS OU OUTRAS PERDAS INTANGÍVEIS (MESMO QUE O GITHUB TENHA SIDO AVISADO DA POSSIBILIDADE DE TAIS DANOS) RELACIONADOS AO SERVIÇO, incluindo, por exemplo: (i) o uso ou a incapacidade de usar o Serviço; (ii) o custo de aquisição de bens e serviços substitutos resultantes de quaisquer bens, dados, informações ou serviços adquiridos ou obtidos ou mensagens recebidas ou transações realizadas por meio do Serviço; (iii) acesso não autorizado ou alteração de suas transmissões ou dados; (iv) declarações ou conduta de qualquer terceiro no Serviço; ou (v) qualquer outro assunto relacionado ao Serviço.

O GitHub reserva-se o direito de, a qualquer momento e de tempos em tempos, modificar ou descontinuar, temporária ou permanentemente, o Serviço (ou qualquer parte dele) com ou sem aviso prévio. O GitHub não será responsável perante você ou terceiros por qualquer alteração de preço, suspensão ou descontinuação do Serviço.

[Miscelânea](#miscellanea)
----------

1. Impossibilidade de renúncia. O não exercício ou aplicação por parte do GitHub de qualquer direito ou cláusula destes Termos do Aplicativo não constituirá renúncia desse direito ou cláusula.

2. Acordo integral. Estes Termos do Aplicativo, juntamente com quaisquer Avisos de Privacidade aplicáveis, constituem o acordo integral entre você e o GitHub e regem o uso do Software, substituindo quaisquer acordos anteriores entre você e o GitHub (incluindo, mas não limitado a, quaisquer versões anteriores dos Termos do Aplicativo ).

3. Lei Aplicável. Você concorda que estes Termos do Aplicativo e seu uso do Software são regidos pela lei da Califórnia e qualquer disputa relacionada ao Software deve ser levada a um tribunal de jurisdição competente localizado em ou próximo a San Francisco, Califórnia.

4. Pacotes de Terceiros. O Software suporta "Pacotes" de terceiros que podem modificar, adicionar, remover ou alterar a funcionalidade do Software. Esses Pacotes não são cobertos por estes Termos do Aplicativo e podem incluir sua própria licença que rege o uso desse pacote específico.

5. Ausência de Modificações; Acordo Completo. Estes Termos do Aplicativo só podem ser modificados por uma emenda por escrito assinada por um representante autorizado do GitHub ou pela publicação pelo GitHub de uma versão revisada. Estes Termos do Aplicativo, juntamente com quaisquer Licenças e Avisos de Código Aberto aplicáveis e a Declaração de Privacidade do GitHub, representam a declaração completa e exclusiva do contrato entre você e nós. Estes Termos do Aplicativo substituem qualquer proposta ou acordo prévio oral ou escrito e quaisquer outras comunicações entre você e o GitHub relacionadas ao assunto destes termos.

6. Políticas de Licença do GitHub. Estes Termos do Aplicativo são licenciados segundo esta [Licença Creative Commons Zero](https://creativecommons.org/publicdomain/zero/1.0/). Para obter detalhes, consulte o [repositório de políticas do site](https://github.com/github/site-policy#license).

7. Entre em contato conosco. Dúvidas sobre os Termos de Serviço? Entre em contato conosco por meio do [Portal de suporte do GitHub](https://support.github.com/).
