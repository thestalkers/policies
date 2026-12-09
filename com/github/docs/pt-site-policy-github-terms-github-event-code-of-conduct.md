Código de conduta do evento GitHub - Documentos do GitHub(function(){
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
4. Código de conduta do evento GitHub

[Site policy](/pt/site-policy)
----------

Neste artigo

Código de conduta do evento GitHub
==========

Copiar Markdown

Copiar MarkdownPode ser usado com qualquer LLM[Exibir como Markdown (abre na nova guia)Abrir página em outra guia](/api/article/body?pathname=/pt/site-policy/github-terms/github-event-code-of-conduct)[Pergunte ao Copilot (abre na nova guia)Abra diretamente no Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fpt%2Fsite-policy%2Fgithub-terms%2Fgithub-event-code-of-conduct.md)

Neste artigo
----------

* [Código de Conduta](#code-of-conduct)

* [Como relatar um incidente](#reporting-an-incident)

* [Crédito](#credit)

[Código de Conduta](#code-of-conduct)
----------

Ao participar de um evento do GitHub, incluindo qualquer um dos eventos ou atividades organizadas pelo GitHub em associação com o evento do GitHub (coletivamente o "Evento"), você declara que leu, entendeu e concorda com o seguinte Código de Conduta do Evento do GitHub (doravante denominado "Código de Conduta"). Este Código de Conduta aplica-se a todos os participantes, palestrantes, expositores, patrocinadores, organizadores, equipe e voluntários (coletivamente "Participantes do Evento") no Evento.

O GitHub valoriza a participação de todos os Participantes do Evento e tem como objetivo criar um evento em que todos os Participantes do Evento tenham uma experiência agradável e gratificante. Dessa forma, espera-se que todos os Participantes do Evento demonstrem respeito e cortesia para com os outros Participantes do Evento durante todo o Evento.

O GitHub se dedica a fornecer uma experiência positiva e livre de assédio para todos, independentemente de idade, gênero, identidade e expressão de gênero, orientação sexual, deficiência, aparência pessoal, tamanho do corpo, etnia, raça, religião, nacionalidade ou nível de experiência.

Não toleramos qualquer forma de assédio aos participantes do evento, nem toleramos qualquer comportamento que possa razoavelmente levar um participante do evento a se sentir inseguro, inseguro ou temeroso por seu bem-estar físico ou emocional. Toda comunicação e comportamento devem ser apropriados para um ambiente profissional que inclua pessoas de diferentes origens.

Exemplos de comportamento encorajado que contribui para um ambiente positivo incluem:

* Usando uma linguagem acolhedora e inclusiva
* Ser respeitoso com diferentes pontos de vista e experiências
* Aceitar críticas construtivas com elegância
* Foco no que é melhor para todos no evento
* Demonstrar empatia com os outros e com os participantes do evento

O comportamento inaceitável inclui, mas não se limita a:

* O uso de linguagem ou imagens sexualizadas
* Contato físico inadequado, atenção ou avanços sexuais
* Comentários ou comportamentos de trollagem, insulto ou depreciativos
* Ataques pessoais ou políticos contra os participantes do evento
* Interrupção contínua de palestras ou quaisquer outros eventos ou atividades organizadas pelo GitHub em associação com o Evento
* Intimidação, perseguição, acompanhamento ou assédio aos Participantes do Evento
* Fotografar ou gravar os participantes do evento sem seu consentimento
* Assédio de qualquer tipo, mesmo que de forma jocosa ou irônica
* Outra conduta que possa ser razoavelmente considerada inadequada em um ambiente profissional

Cada Participante do Evento é inteiramente responsável por suas próprias ações.

Obrigado por ajudar a tornar este um espaço acolhedor e amigável para todos.

[Como relatar um incidente](#reporting-an-incident)
----------

Se estiver sendo assediado, se perceber que outra pessoa está sendo assediada, se tiver qualquer outra preocupação ou se acreditar que um Participante do Evento não está agindo em conformidade com este Código de Conduta, fale diretamente com um oficial de segurança do local ou com um funcionário do GitHub para obter ajuda urgente ou envie-nos um e-mail para [events@github.com](mailto:events@github.com) para questões não urgentes. Em situações de risco de vida, disque 911 imediatamente.

Os funcionários do GitHub ficarão felizes em ajudar os Participantes do Evento a entrar em contato com a segurança ou com as autoridades policiais locais, escoltá-los para um local seguro ou, de outra forma, ajudar as pessoas que sofrerem assédio a se sentirem seguras durante o Evento.

[Crédito](#credit)
----------

Partes deste Código de Conduta são baseadas no exemplo de política antiassédio do wiki Geek Feminism, criado pela Ada Initiative e por outros voluntários, sob uma licença da Creative Commons Zero.
