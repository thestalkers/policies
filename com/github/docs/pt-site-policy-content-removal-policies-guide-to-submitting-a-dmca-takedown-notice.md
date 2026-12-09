Guia para enviar um aviso de remoção da DMCA - Documentos do GitHub(function(){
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
3. [Políticas de remoção de conteúdo](/pt/site-policy/content-removal-policies)
4. Guia para enviar um aviso de remoção da DMCA

[Site policy](/pt/site-policy)
----------

Neste artigo

Guia para enviar um aviso de remoção da DMCA
==========

Copiar Markdown

Copiar MarkdownPode ser usado com qualquer LLM[Exibir como Markdown (abre na nova guia)Abrir página em outra guia](/api/article/body?pathname=/pt/site-policy/content-removal-policies/guide-to-submitting-a-dmca-takedown-notice)[Pergunte ao Copilot (abre na nova guia)Abra diretamente no Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fpt%2Fsite-policy%2Fcontent-removal-policies%2Fguide-to-submitting-a-dmca-takedown-notice.md)

Neste artigo
----------

* [Antes que você comece](#before-you-start)

* [Sua reclamação deve...](#your-complaint-must-)

* [Reclamações sobre a tecnologia anti-evasão](#complaints-about-anti-circumvention-technology)

* [Como enviar sua reclamação](#how-to-submit-your-complaint)

Este guia descreve as informações que o GitHub precisa para processar uma solicitação de remoção de DMCA. Se você tiver dúvidas mais gerais sobre o que é a DMCA ou como o GitHub processa solicitações de remoção da DMCA, consulte nossa [Política de Remoção da DMCA](/pt/site-policy/content-removal-policies/dmca-takedown-policy).

Devido ao tipo de conteúdo que o GitHub hospeda (principalmente código de software) e à maneira como esse conteúdo é gerenciado (com Git), precisamos que as reclamações sejam o mais específicas possível. Essas diretrizes foram elaboradas para tornar o processamento de notificações de supostas infrações o mais simples possível. Nosso formulário de notificação apresentado abaixo é consistente com o formulário sugerido pelo estatuto da DMCA, que pode ser encontrado no site oficial do US Copyright Office: <https://www.copyright.gov>.

Como em todas as questões jurídicas, é sempre melhor consultar um profissional sobre suas dúvidas ou situações específicas. Nós encorajamos você a fazê-lo antes de tomar qualquer ação que possa afetar seus direitos. Este guia não é aconselhamento jurídico e não deve ser considerado como tal.

[Antes que você comece](#before-you-start)
----------

***Diga a verdade.*** O DMCA exige que você faça uma declaração juramentada em sua reclamação de direitos autorais *sob pena de perjúrio*. É um crime federal mentir intencionalmente em uma declaração juramentada. (*Consulte o*[Código dos EUA, Título 18, Seção 1621](https://www.gpo.gov/fdsys/pkg/USCODE-2011-title18/html/USCODE-2011-title18-partI-chap79-sec1621.htm).) O envio de informações falsas também pode ocasionar obrigações civis, ou seja, você pode ser processado por danos financeiros. A própria DMCA [prevê perdas e danos](https://en.wikipedia.org/wiki/Online_Copyright_Infringement_Liability_Limitation_Act#%C2%A7_512(f)_Misrepresentations) contra qualquer pessoa que alegue falsamente que uma atividade ou um material é infrator.

***Investigar.*** Milhões de usuários e organizações dedicam seus corações e almas aos projetos que criam e para os quais contribuem no GitHub. A apresentação de uma reclamação DMCA contra tal projeto é uma alegação legal séria que traz consequências reais para pessoas reais. Por isso, pedimos que você conduza uma investigação completa e consulte um advogado antes de enviar uma remoção para garantir que o uso não seja realmente permitido.

***Primeiro pergunte gentilmente.*** Um ótimo primeiro passo antes de nos enviar um aviso de remoção é tentar entrar em contato diretamente com o usuário. Eles podem ter listado informações de contato em sua página de perfil público ou no README do repositório, ou você pode entrar em contato abrindo um problema ou pull request no repositório. Isso não é estritamente necessário, mas é elegante.

***Envie a solicitação correta.*** Só podemos aceitar avisos de remoção da DMCA para trabalhos protegidos por direitos autorais e que identifiquem um trabalho específico protegido por direitos autorais. Se você tiver uma reclamação sobre abuso de marca registrada, consulte nossa [política de marcas registradas](/pt/site-policy/content-removal-policies/github-trademark-policy). Se você deseja remover dados sigilosos, como senhas, consulte nossa [política sobre dados sigilosos](/pt/site-policy/content-removal-policies/github-private-information-removal-policy). Se você estiver lidando com difamação ou outro comportamento abusivo, consulte nossas [Diretrizes da Comunidade](/pt/site-policy/github-terms/github-community-guidelines).

***O código é diferente de outro conteúdo criativo.*** O GitHub foi desenvolvido para colaboração em código de software. Isso torna a identificação de uma violação de direitos autorais válida mais complicada do que seria para, digamos, fotos, músicas ou vídeos.

Há vários motivos pelos quais o código é diferente de outros conteúdos criativos. Por exemplo:

* Um repositório pode incluir pedaços de código de muitas pessoas diferentes, mas apenas um arquivo ou até mesmo uma sub-rotina dentro de um arquivo infringe seus direitos autorais.
* O código mistura funcionalidade com expressão criativa, mas os direitos autorais protegem apenas os elementos expressivos, não as partes funcionais.
* Muitas vezes há licenças a serem consideradas. Só porque um pedaço de código tem um aviso de direitos autorais não significa necessariamente que ele está infringindo. É possível que o código esteja sendo usado de acordo com uma licença de código aberto.
* Um uso específico pode ser [permitido](https://www.lumendatabase.org/topics/22) se usar apenas uma pequena quantidade de conteúdo protegido por direitos autorais, usar esse conteúdo de maneira transformadora, usá-lo para fins educacionais ou alguma combinação dos itens acima. Como o código naturalmente se presta a esses usos, cada caso de uso é diferente e deve ser considerado separadamente.
* O código pode ser acusado de infringir de muitas maneiras diferentes, exigindo explicações detalhadas e identificações de obras.

Esta lista não é exaustiva, e é por isso que falar com um profissional jurídico sobre sua reclamação proposta é duplamente importante ao lidar com código.

***Ausência de bots.*** Você deve ter um profissional treinado para avaliar os fatos de cada aviso de remoção que você enviar. Se você está terceirizando seus esforços para terceiros, certifique-se de saber como eles operam e certifique-se de que eles não estejam usando bots automatizados para enviar reclamações em massa. Essas reclamações geralmente são inválidas e processá-las resulta na desativação de projetos desnecessariamente!

***Questões de direitos autorais são difíceis.*** Pode ser muito difícil determinar se uma determinada obra está ou não protegida por direitos autorais. Por exemplo, fatos (incluindo dados) geralmente não são protegidos por direitos autorais. Palavras e frases curtas geralmente não são protegidas por direitos autorais. URLs e nomes de domínio geralmente não são protegidos por direitos autorais. Como você só pode usar o processo DMCA para direcionar conteúdo protegido por direitos autorais, fale com um advogado se tiver dúvidas sobre se seu conteúdo pode ou não ser protegido.

***Você pode receber uma contranotificação.*** Qualquer usuário afetado por sua notificação de remoção pode decidir enviar uma [contranotificação](/pt/site-policy/content-removal-policies/guide-to-submitting-a-dmca-counter-notice). Se o fizerem, reativaremos seu conteúdo dentro de 10 a 14 dias, a menos que você nos notifique de que iniciou uma ação legal para impedir que o usuário se envolva em atividades infratoras relacionadas ao conteúdo no GitHub.

***Sua reclamação será publicada.*** Conforme observado em nossa [Política de Remoção da DMCA](/pt/site-policy/content-removal-policies/dmca-takedown-policy#e-transparency), depois de editar as informações pessoais, publicamos todas as notificações de remoção completas e acionáveis em <https://github.com/github/dmca>.

***O GitHub não é o juiz.*** O GitHub exerce pouca discrição no processo além de determinar se os avisos atendem aos requisitos mínimos da DMCA. Cabe às partes (e seus advogados) avaliar o mérito de suas reivindicações, lembrando que as notificações devem ser feitas sob pena de perjúrio.

[Sua reclamação deve...](#your-complaint-must-)
----------

1. **Incluir a seguinte declaração: “Li e entendi o Guia do GitHub para protocolar uma notificação da DMCA.”** Não nos recusaremos a processar uma reclamação completa se você não incluir esta declaração. Mas saberemos que você não leu essas diretrizes e podemos solicitar que você volte e faça isso.

2. **Identificar o trabalho protegido por direitos autorais que você acredita ter sido violado.** Essas informações são importantes porque ajudam o usuário afetado a avaliar sua reclamação e dar a ele a capacidade de comparar seu trabalho com o dele. A especificidade de sua identificação dependerá da natureza do trabalho que você acredita ter sido infringido. Se você publicou seu trabalho, pode simplesmente vincular de volta a uma página da web onde ele está. Se for proprietário e não publicado, você pode descrevê-lo e explicar que é proprietário. Se você o registrou no Copyright Office, você deve incluir o número de registro. Se você está alegando que o conteúdo hospedado é uma cópia direta e literal do seu trabalho, você também pode explicar esse fato.

3. **Identificar o material que você alega estar violando o trabalho protegido por direitos autorais indicado no item 2 acima.** É importante ser o mais específico possível na sua identificação. Essa identificação precisa ser razoavelmente suficiente para permitir que o GitHub localize o material. No mínimo, isso significa que você deve incluir o URL do material que supostamente viola seus direitos autorais. Se você alegar que menos de um repositório inteiro infringe, identifique os arquivos específicos ou números de linha dentro de um arquivo que você alega infringir. Se você alegar que todo o conteúdo em um URL viola, seja explícito sobre isso também.

   * O GitHub *não* desativará automaticamente [forks](/pt/site-policy/content-removal-policies/dmca-takedown-policy#b-what-about-forks-or-whats-a-fork) ao desabilitar um repositório pai. Se você investigou e analisou as bifurcações de um repositório e acredita que eles também estão infringindo, identifique explicitamente cada bifurcação supostamente infratora. Confirme também que você investigou cada caso individual e que suas declarações juramentadas se aplicam a cada fork identificado. Em casos raros, você pode estar alegando violação de direitos autorais em um repositório completo que está sendo ativamente bifurcado. Se, no momento em que você enviou sua notificação, você identificou todas as bifurcações existentes desse repositório como supostamente infratoras, processaremos uma reivindicação válida contra todas as bifurcações nessa rede no momento em que processarmos a notificação. Faríamos isso dada a probabilidade de todos os forks recém-criados conterem o mesmo conteúdo. Além disso, se a rede denunciada que contém o conteúdo supostamente infrator for maior que cem (100) repositórios e, portanto, for difícil de revisar em sua totalidade, podemos considerar a desativação de toda a rede se você declarar em seu aviso que "Com base no número representativo de forks que você revisou, acredito que todos ou a maioria dos forks estão infringindo na mesma medida que o repositório pai." Sua declaração juramentada se aplicaria a esta declaração.

4. **Explicar o que o usuário afetado precisaria fazer para remediar a violação.** Novamente, a especificidade é importante. Quando encaminharmos sua reclamação ao usuário, isso informará o que ele precisa fazer para evitar que o restante do conteúdo seja desativado. O usuário só precisa adicionar uma declaração de atribuição? Eles precisam excluir certas linhas em seu código ou arquivos inteiros? Obviamente, entendemos que, em alguns casos, todo o conteúdo de um usuário pode ser acusado de violação e não há nada que ele possa fazer a não ser excluir tudo. Se for esse o caso, por favor, deixe isso claro também.

5. **Fornecer suas informações de contato.** Inclua seu endereço de e-mail, nome, número de telefone e endereço físico.

6. **Fornecer informações de contato, se você souber, do suposto infrator.** Normalmente, isso será atendido fornecendo o nome de usuário do GitHub associado ao conteúdo supostamente infrator. Mas pode haver casos em que você tenha conhecimento adicional sobre o suposto infrator. Se sim, compartilhe essa informação conosco.

7. **Incluir a seguinte declaração: “Acredito de boa-fé que o uso dos materiais protegidos por direitos autorais descritos acima nas páginas da Web infratoras não é autorizado pelo proprietário do direito autoral, nem pelo seu agente, nem pela lei. Levei em consideração o uso justo.”**

8. **Além disso, incluir a seguinte declaração: “Juro, sob pena de perjúrio, que as informações nesta notificação são precisas e que sou o proprietário do direito autoral, ou estou autorizado a agir em nome do proprietário, de um direito exclusivo que supostamente foi infringido.”**

9. **Incluir sua assinatura física ou eletrônica.**

[Reclamações sobre a tecnologia anti-evasão](#complaints-about-anti-circumvention-technology)
----------

A Lei de Direitos Autorais também proíbe a evasão de medidas tecnológicas que efetivamente controlam o acesso a obras protegidas por direitos autorais. Se você acredita que o conteúdo hospedado no GitHub viola essa proibição, envie-nos um relatório por meio de nosso[Formulário de reivindicações de direitos autorais](https://github.com/contact/dmca). Uma reivindicação de evasão deve incluir os seguintes detalhes sobre as medidas técnicas em vigor e a maneira pela qual o projeto acusado as contorna. Especificamente, o aviso ao GitHub deve incluir declarações detalhadas que descrevam:

1. Quais são as medidas técnicas;
2. Como eles efetivamente controlam o acesso ao material protegido por direitos autorais; e
3. Como o projeto acusado é projetado para contornar suas medidas de proteção tecnológica descritas anteriormente.

[Como enviar sua reclamação](#how-to-submit-your-complaint)
----------

A maneira mais rápida de obter uma resposta é inserir suas informações e responder a todas as perguntas em nosso[Formulário de reivindicações de direitos autorais](https://github.com/contact/dmca).

Você também pode enviar uma notificação por email para [copyright@github.com](mailto:copyright@github.com). Você pode incluir um anexo, se desejar, mas inclua também uma versão em texto simples de sua carta no corpo de sua mensagem.

Se você precisar enviar sua notificação pelos correios, também poderá fazê-lo, mas levará *substancialmente* mais tempo para recebermos e respondermos a notificação. Os avisos que recebemos por e-mail em texto simples têm uma resposta muito mais rápida do que anexos em PDF ou correio físico. Se você ainda deseja nos enviar seu aviso, nosso endereço físico é:

```
GitHub, Inc
Attn: DMCA Agent
88 Colin P Kelly Jr St
San Francisco, CA. 94107

```
