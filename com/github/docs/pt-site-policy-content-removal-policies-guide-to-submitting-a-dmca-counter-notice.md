Guia para enviar uma contranotificação da DMCA - Documentos do GitHub(function(){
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
4. Guia para enviar uma contranotificação da DMCA

[Site policy](/pt/site-policy)
----------

Neste artigo

Guia para enviar uma contranotificação da DMCA
==========

Copiar Markdown

Copiar MarkdownPode ser usado com qualquer LLM[Exibir como Markdown (abre na nova guia)Abrir página em outra guia](/api/article/body?pathname=/pt/site-policy/content-removal-policies/guide-to-submitting-a-dmca-counter-notice)[Pergunte ao Copilot (abre na nova guia)Abra diretamente no Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fpt%2Fsite-policy%2Fcontent-removal-policies%2Fguide-to-submitting-a-dmca-counter-notice.md)

Neste artigo
----------

* [Antes que você comece](#before-you-start)

* [Sua Contra Notificação Deve...](#your-counter-notice-must)

* [Como enviar sua contranotificação](#how-to-submit-your-counter-notice)

Este guia descreve as informações que o GitHub precisa para processar uma contranotificação para uma solicitação de remoção de DMCA. Se você tiver dúvidas mais gerais sobre o que é a DMCA ou como o GitHub processa solicitações de remoção da DMCA, consulte nossa [Política de Remoção da DMCA](/pt/site-policy/content-removal-policies/dmca-takedown-policy).

Se você acredita que seu conteúdo no GitHub foi desativado por engano por uma solicitação de remoção da DMCA, você tem o direito de contestar a remoção enviando uma contranotificação. Se o fizer, aguardaremos de 10 a 14 dias e, em seguida, reativaremos seu conteúdo, a menos que o proprietário dos direitos autorais inicie uma ação legal contra você antes disso. Nosso formulário de contranotificação apresentado abaixo é consistente com o formulário sugerido pelo estatuto da DMCA, que pode ser encontrado no site oficial do US Copyright Office: <https://www.copyright.gov>.

Como em todas as questões jurídicas, é sempre melhor consultar um profissional sobre suas dúvidas ou situações específicas. Nós encorajamos você a fazê-lo antes de tomar qualquer ação que possa afetar seus direitos. Este guia não é aconselhamento jurídico e não deve ser considerado como tal.

[Antes que você comece](#before-you-start)
----------

***Diga a verdade.*** A DMCA exige que você faça um juramento em relação à sua contranotificação *sob pena de perjúrio*. É um crime federal mentir intencionalmente em uma declaração juramentada. (*Consulte o*[Código dos EUA, Título 18, Seção 1621](https://www.gpo.gov/fdsys/pkg/USCODE-2011-title18/html/USCODE-2011-title18-partI-chap79-sec1621.htm).) O envio de informações falsas também pode ocasionar responsabilidade civil, ou seja, você pode ser processado por danos financeiros.

***Investigar.*** O envio de uma contranotificação DMCA pode ter consequências legais reais. Se a parte reclamante discordar de que o aviso de remoção foi incorreto, ela poderá decidir entrar com uma ação judicial contra você para manter o conteúdo desativado. Você deve conduzir uma investigação completa sobre as alegações feitas na notificação de remoção e provavelmente conversar com um advogado antes de enviar uma contranotificação.

***Você deve ter um bom motivo para enviar uma contranotificação.*** Para registrar uma contranotificação, você deve ter "uma crença de boa fé de que o material foi removido ou desativado como resultado de um erro ou identificação incorreta do material a ser removido ou desativado". ([Código dos EUA, Título 17, Seção 512(g)](https://www.copyright.gov/title17/92chap5.html#512).) Decidir explicar por que acredita que houve um erro cabe a você e ao seu advogado, mas você *precisa* identificar um erro antes de enviar uma contranotificação. No passado, recebemos contranotificações citando erros na notificação de remoção, como: a parte reclamante não possui os direitos autorais; eu tenho uma licença; o código foi lançado sob uma licença de código aberto que permite o uso; ou a reclamação não leva em conta o fato de que o uso é protegido pela doutrina do uso justo. Claro, pode haver outros defeitos com o aviso de remoção.

***As leis de direitos autorais são complicadas.*** Às vezes, um aviso de remoção pode alegar violação de uma maneira que parece estranha ou indireta. As leis de direitos autorais são complicadas e podem levar a alguns resultados inesperados. Em alguns casos, um aviso de remoção pode alegar que seu código-fonte é infringido devido ao que ele pode fazer depois de compilado e executado. Por exemplo:

* A notificação pode alegar que seu software é usado para [burlar controles de acesso](https://www.copyright.gov/title17/92chap12.html) a obras protegidas por direitos autorais.
* [Às vezes](https://www.copyright.gov/docs/mgm/) distribuir software poderá constituir uma violação de direitos autorais, se você induzir os usuários finais a usar o software para violar obras protegidas por direitos autorais.
* Uma reclamação de direitos autorais também pode se basear em [cópia não literal](https://en.wikipedia.org/wiki/Substantial_similarity) de elementos de design do software e não no próprio código-fonte. Em outras palavras, alguém enviou uma notificação dizendo que acha que seu *projeto* se parece muito com o dele.

Estes são apenas alguns exemplos das complexidades da lei de direitos autorais. Como há muitas nuances na lei e algumas questões não resolvidas nesses tipos de casos, é especialmente importante obter aconselhamento profissional se as alegações de violação não parecerem diretas.

***Uma contranotificação é uma declaração legal.*** Exigimos que você preencha todos os campos de uma contranotificação completamente, porque uma contranotificação é uma declaração legal – não apenas para nós, mas para a parte reclamante. Como mencionamos acima, se a parte reclamante desejar manter o conteúdo desativado após receber uma contranotificação, ela precisará iniciar uma ação judicial buscando uma ordem judicial para impedir que você se envolva em atividades infratoras relacionadas ao conteúdo no GitHub. Em outras palavras, você pode ser processado (e você concorda com isso no contra-aviso).

***Sua contranotificação será publicada.*** Conforme observado em nossa [Política de Remoção da DMCA](/pt/site-policy/content-removal-policies/dmca-takedown-policy#e-transparency), **depois de editar as informações pessoais,** publicamos todas as contranotificações completas e acionáveis em <https://github.com/github/dmca>. Observe também que, embora publiquemos publicamente apenas avisos editados, podemos fornecer uma cópia completa não editada de quaisquer avisos que recebermos diretamente a qualquer parte cujos direitos sejam afetados por eles. Se estiver preocupado com sua privacidade, você pode pedir a um advogado ou outro representante legal que registre a contranotificação em seu nome.

***O GitHub não é o juiz.*** O GitHub exerce pouca discrição nesse processo além de determinar se os avisos atendem aos requisitos mínimos da DMCA. Cabe às partes (e seus advogados) avaliar o mérito de suas reivindicações, lembrando que as notificações devem ser feitas sob pena de perjúrio.

***Recursos adicionais.*** Se precisar de ajuda adicional, há muitos recursos de autoajuda online. A Lumen tem um conjunto informativo de guias sobre [direito autoral](https://www.lumendatabase.org/topics/5) e [Porto seguro da DMCA](https://www.lumendatabase.org/topics/14). Se você estiver envolvido com um projeto de código aberto que precise de aconselhamento jurídico, você pode entrar em contato com a [Software Freedom Law Center](https://www.softwarefreedom.org/about/contact/). E se você acha que tem um caso particularmente desafiador, organizações sem fins lucrativos como a [Electronic Frontier Foundation](https://www.eff.org/pages/legal-assistance) também podem ajudar diretamente ou encaminhar você a um advogado.

[Sua Contra Notificação Deve...](#your-counter-notice-must)
----------

1. **Incluir a seguinte declaração: “Li e entendi o Guia do GitHub para Protocolar uma Contranotificação da DMCA.”**Não nos recusaremos a processar uma contranotificação completa se você não incluir esta declaração; no entanto, saberemos que você não leu essas diretrizes e podemos solicitar que você volte e faça isso.

2. ***Identificar o conteúdo que foi desativado e o local onde ele apareceu.*** O conteúdo desativado deveria ter sido identificado por URL no aviso de remoção. Você só precisa copiar os URLs que deseja desafiar.

3. **Fornecer suas informações de contato.**Inclua seu endereço de e-mail, nome, número de telefone e endereço físico.

4. ***Incluir a seguinte declaração: “Juro, sob pena de perjúrio, que tenho uma crença de boa-fé de que o material foi removido ou desativado como resultado de um erro ou identificação incorreta do material a ser removido ou desativado.”*** Você também pode optar por comunicar os motivos pelos quais acredita que houve um erro ou identificação incorreta. Se você pensar em sua contranotificação como uma "nota" para a parte reclamante, esta é uma chance de explicar por que ela não deve dar o próximo passo e entrar com uma ação judicial em resposta. Este é mais um motivo para trabalhar com um advogado ao enviar uma contranotificação.

5. ***Incluir a seguinte declaração: “Concordo com a jurisdição do Tribunal Distrital Federal para o distrito judicial em que meu endereço está localizado (se nos Estados Unidos, caso contrário, o Distrito Norte da Califórnia, onde o GitHub está localizado), e aceitarei a citação da pessoa que forneceu a notificação da DMCA ou um agente dessa pessoa.”***

6. **Incluir sua assinatura física ou eletrônica.**

[Como enviar sua contranotificação](#how-to-submit-your-counter-notice)
----------

A maneira mais rápida de obter uma resposta é inserir suas informações e responder a todas as perguntas em nosso[Formulário de reivindicações de direitos autorais](https://github.com/contact/dmca).

Você também pode enviar uma notificação por email para [copyright@github.com](mailto:copyright@github.com). Você pode incluir um anexo, se desejar, mas inclua também uma versão em texto simples de sua carta no corpo de sua mensagem.

Se você precisar enviar sua notificação pelos correios, também poderá fazê-lo, mas levará *substancialmente* mais tempo para recebermos e respondermos à notificação, e o período de espera de 10 a 14 dias começa a partir do momento em que *recebemos* sua contranotificação. Os avisos que recebemos por e-mail em texto simples têm uma resposta muito mais rápida do que anexos em PDF ou correio físico. Se você ainda deseja nos enviar seu aviso, nosso endereço físico é:

```
GitHub, Inc
Attn: DMCA Agent
88 Colin P Kelly Jr St
San Francisco, CA. 94107

```
