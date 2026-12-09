Termos do Programa de Pesquisa GitHub - Documentos do GitHub(function(){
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
4. Termos do Programa de Pesquisa GitHub

[Site policy](/pt/site-policy)
----------

Neste artigo

Termos do Programa de Pesquisa GitHub
==========

Copiar Markdown

Copiar MarkdownPode ser usado com qualquer LLM[Exibir como Markdown (abre na nova guia)Abrir página em outra guia](/api/article/body?pathname=/pt/site-policy/github-terms/github-research-program-terms)[Pergunte ao Copilot (abre na nova guia)Abra diretamente no Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fpt%2Fsite-policy%2Fgithub-terms%2Fgithub-research-program-terms.md)

Neste artigo
----------

* [R. Seu feedback](#a-your-feedback)

* [B. Confidencialidade](#b-confidentiality)

* [C. Reserva de direitos](#c-reservation-of-rights)

* [D. Privacidade](#d-privacy)

* [E. Termos de Serviços e Software do GitHub](#e-github-services-and-software-terms)

* [F. Isenção de garantias](#f-disclaimer-of-warranties)

* [G. Limitação de responsabilidade.](#g-limitation-of-liability)

* [H. Disposições Gerais](#h-miscellaneous)

Bem-vindo ao Programa de Pesquisa do GitHub (o "Programa")! Para participar, precisamos que você concorde com um conjunto especial de termos, o Contrato do Programa de Pesquisa do GitHub ("Contrato").

Este Contrato é um contrato legal entre você ("você", "seu") e o GitHub, Inc. ("GitHub", "nós" ou "nos"). Certifique-se de ler este Contrato com atenção – você só pode ser um participante do Programa se aceitar todos os termos deste Contrato. Ao participar do Programa de qualquer forma – por exemplo, acessando informações sobre produtos ou serviços do GitHub que ainda não estão disponíveis para o público em geral – você concorda em cumprir todos os termos deste Contrato.

[R. Seu feedback](#a-your-feedback)
----------

Estamos sempre tentando melhorar nossos produtos e serviços, e seu feedback como participante do Programa nos ajudará a fazer isso. Se você optar por nos fornecer quaisquer ideias, know-how, algoritmos, contribuições de código, sugestões, solicitações de aprimoramento, recomendações ou qualquer outro feedback para nossos produtos ou serviços por meio do Programa (coletivamente, "Feedback"), precisamos dos direitos legais para usar e analisar essas informações para esses fins. Em juridiquês, isso significa que você concede ao GitHub uma licença livre de royalties, totalmente paga, mundial, transferível, sublicenciável, irrevogável e perpétua para implementar, usar, modificar, explorar comercialmente e/ou incorporar o Feedback em nossos produtos, serviços, e documentação.

[B. Confidencialidade](#b-confidentiality)
----------

O GitHub pode fornecer a você acesso a informações especiais que não estão disponíveis para o resto do mundo com o objetivo de nos fornecer feedback por meio do Programa (o "Finalidade"). Devido à natureza sensível dessas informações, é importante para nós garantir que você mantenha essas informações em segredo.

Você concorda que quaisquer informações não públicas que compartilharmos com você ou às quais você possa ter acesso como participante do Programa serão consideradas informações confidenciais do GitHub (coletivamente, "Informações Confidenciais"), independentemente de estarem marcadas ou identificadas como tal. Você concorda em usar essas Informações Confidenciais apenas para o Propósito declarado acima, e não para qualquer outro propósito. Você deve ter o mesmo grau de cuidado que teria com suas informações confidenciais, mas não menos do que precauções razoáveis para evitar qualquer uso não autorizado, divulgação, publicação ou disseminação de nossas Informações Confidenciais. Você se compromete a não divulgar, publicar ou divulgar quaisquer Informações Confidenciais a terceiros.

Você entende que a divulgação ou uso não autorizado de nossas Informações Confidenciais pode nos causar danos irreparáveis e danos significativos que podem ser difíceis de quantificar. Assim, você concorda que teremos o direito de buscar uma medida cautelar imediata para garantir que você cumpra este Contrato, além de quaisquer outros direitos e recursos que possamos ter. Se você for obrigado por lei, regulamento ou uma ordem válida de um tribunal de jurisdição competente a divulgar nossas Informações Confidenciais, você poderá fazê-lo, mas somente se nos notificar antes de fazê-lo, e fizer o possível para limitar tal divulgação e buscar tratamento confidencial e protetor de tais informações.

As obrigações previstas nesta Seção 2 não se aplicam às informações que você possa provar: que (i) estavam disponíveis ao público antes de serem divulgadas a você; (ii) se tornaram geralmente disponíveis ao público depois que as divulgamos a você, por nenhuma ação ou omissão de sua parte ou por parte de seus funcionários ou prestadores de serviços; (iii) eram do seu conhecimento antes de divulgarmos a você; (iv) foram divulgadas a você por um terceiro, que não tinha nenhuma obrigação de confidencialidade em relação a isso; (v) você desenvolveu de forma independente sem violação de qualquer obrigação de confidencialidade para conosco ou qualquer terceiro; ou (vi) lhe demos permissão para divulgar, por escrito e assinado por um de nossos representantes autorizados.

[C. Reserva de direitos](#c-reservation-of-rights)
----------

Todas as Informações Confidenciais permanecem propriedade única e exclusiva do GitHub. Nenhuma das partes adquire quaisquer direitos de propriedade intelectual sob este Contrato, a menos que expressamente especificado neste documento.

[D. Privacidade](#d-privacy)
----------

Ao participar deste Programa, você concorda com o uso de suas informações pessoais para fins de pesquisa e não para quaisquer outros fins. Como parte do Programa, podemos usar suas informações pessoais para contatá-lo ou reter suas informações para contatá-lo posteriormente. As informações pessoais não incluem informações agregadas e não de identificação pessoal. Podemos usar informações agregadas ou outras informações não pessoais coletadas por meio do programa para operar, analisar e melhorar nossos produtos e serviços.

Você pode retirar seu consentimento a qualquer momento e solicitar o acesso ou a exclusão das informações pessoais que mantemos sobre você. Para obter mais informações sobre como você pode acessar, atualizar, alterar ou excluir as informações pessoais que o GitHub coleta por meio do Programa, consulte a [Política de Privacidade do GitHub](/pt/site-policy/privacy-policies/github-general-privacy-statement) ou entre em contato usando[Formulário de contato de privacidade](https://github.com/contact/privacy).

[E. Termos de Serviços e Software do GitHub](#e-github-services-and-software-terms)
----------

Se o acesso aos serviços ou software do GitHub for necessário para participar de determinados estudos ou atividades do Programa, os serviços ou contrato de software aplicáveis serão aplicados ao seu uso desses produtos (os "Termos geralmente aplicáveis"). No caso de um conflito direto entre este Contrato e os Termos de Aplicação Geral, seus Termos de Aplicação Geral prevalecerão, exceto com relação a qualquer uso de Informações Confidenciais (conforme definido abaixo), caso em que este Contrato prevalecerá.

[F. Isenção de garantias](#f-disclaimer-of-warranties)
----------

Todas as Informações Confidenciais e outros materiais que você recebe por meio do Programa são fornecidos "no estado em que se encontram" e sem garantia de qualquer tipo. Sem limitar isso, renunciamos expressamente a todas as garantias, sejam expressas, implícitas ou estatutárias, em relação ao Programa, incluindo, sem limitação, qualquer garantia de comercialização, adequação a uma finalidade específica, título, segurança, precisão e não violação.

[G. Limitação de responsabilidade.](#g-limitation-of-liability)
----------

Exceto quando proibido por lei, você entende e concorda que não seremos responsáveis perante você ou terceiros por qualquer perda de lucros, uso, boa vontade ou dados, ou por quaisquer danos incidentais, indiretos, especiais, consequenciais ou exemplares.

Nossa responsabilidade é limitada, independentemente de termos sido informados ou não sobre a possibilidade de tais danos, e mesmo se um recurso estabelecido neste Contrato for considerado como tendo falhado em seu propósito essencial. Não teremos nenhuma responsabilidade por qualquer falha ou atraso devido a questões além do nosso controle razoável.

[H. Disposições Gerais](#h-miscellaneous)
----------

### [1. Lei Aplicável](#1-governing-law) ###

Exceto na medida em que a lei aplicável disponha de outra forma, este Contrato entre você e o GitHub e qualquer acesso ou uso do Site ou do Serviço são regidos pelas leis federais dos Estados Unidos da América e pelas leis do Estado da Califórnia, sem considerar para conflito de disposições legais. Você e o GitHub concordam em se submeter à jurisdição e foro exclusivos dos tribunais localizados na cidade e condado de São Francisco, Califórnia.

### [2. Impossibilidade de Cessão](#2-non-assignability) ###

O GitHub pode ceder ou delegar este Contrato, no todo ou em parte, a qualquer pessoa ou entidade a qualquer momento com ou sem o seu consentimento, incluindo a concessão de licença na Seção A. Você não pode ceder ou delegar quaisquer direitos ou obrigações sob este Contrato sem nosso consentimento prévio por escrito e qualquer atribuição e delegação não autorizada por você é nula.

### [4. Autonomia das Cláusulas, Impossibilidade de Renúncia e Sobrevivência](#3-severability-no-waiver-and-survival) ###

Se qualquer parte deste Contrato for considerada inválida ou inexequível, essa parte do Contrato será interpretada para refletir a intenção original das partes. As partes remanescentes permanecerão em pleno vigor e efeito. Qualquer falha por parte do GitHub em aplicar qualquer disposição deste Contrato não será considerada uma renúncia ao nosso direito de aplicar tal disposição. Nossos direitos sob este Contrato sobreviverão a qualquer rescisão deste Contrato.

### [5. Aditamentos; Acordo Integral](#4-amendments-complete-agreement) ###

Este Contrato só pode ser modificado por um aditamento escrito assinado por um representante autorizado do GitHub. Este Contrato, juntamente com os Termos Geralmente Aplicáveis e a Declaração de Privacidade do GitHub, representam a declaração completa e exclusiva do contrato entre você e nós. Este Contrato substitui qualquer proposta ou contrato anterior, oral ou escrito, e quaisquer outras comunicações entre você e o GitHub relacionadas ao assunto destes termos, incluindo quaisquer contratos de confidencialidade ou não divulgação.
