Termos de Serviço do GitHub Marketplace - Documentos do GitHub(function(){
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
4. Termos de Serviço do GitHub Marketplace

[Site policy](/pt/site-policy)
----------

Neste artigo

Termos de Serviço do GitHub Marketplace
==========

Copiar Markdown

Copiar MarkdownPode ser usado com qualquer LLM[Exibir como Markdown (abre na nova guia)Abrir página em outra guia](/api/article/body?pathname=/pt/site-policy/github-terms/github-marketplace-terms-of-service)[Pergunte ao Copilot (abre na nova guia)Abra diretamente no Copilot Chat](https://github.com/copilot?prompt=I%20need%20help%20with%20this%20GitHub%20Docs%20page%3A%20https%3A%2F%2Fdocs.github.com%2Fpt%2Fsite-policy%2Fgithub-terms%2Fgithub-marketplace-terms-of-service.md)

Neste artigo
----------

* [A. Termos de Serviço do GitHub.com](#a-githubcoms-terms-of-service)

* [B. Requisitos de Uso](#b-use-requirements)

* [C. Produtos para desenvolvedores e provedores de produtos](#c-developer-products-and-product-providers)

* [D. Pagamento, Cronograma de Cobrança e Cancelamento](#d-payment-billing-schedule-and-cancellation)

* [E. Seus dados e a política de privacidade do GitHub](#e-your-data-and-githubs-privacy-policy)

* [F. Direitos aos produtos do desenvolvedor](#f-rights-to-developer-products)

* [G. Atualizações para produtos do desenvolvedor](#g-updates-to-developer-products)

* [H. Bloqueio de produto do desenvolvedor](#h-developer-product-blocking)

* [I. Isenção de responsabilidade; Limitação de responsabilidade; Liberação e Indenização](#i-disclaimer-limitation-of-liability-release-and-indemnification)

* [J. Miscelânea](#j-miscellanea)

Bem-vindo ao GitHub Marketplace ("Marketplace")! Estamos felizes por você estar aqui. Leia estes Termos de Serviço ("Termos do Mercado") cuidadosamente antes de acessar ou usar o GitHub Marketplace. O GitHub Marketplace é uma plataforma que permite selecionar aplicativos ou ações do desenvolvedor (gratuitamente ou mediante taxa) que podem ser usados com sua conta GitHub.com ("Produtos do desenvolvedor"). Embora oferecidos pelo GitHub, Inc. ("GitHub", "nós", "nos"), os Produtos do Desenvolvedor podem ser desenvolvidos e mantidos pelo GitHub ou por fornecedores de software de terceiros. Sua seleção ou uso de Produtos do Desenvolvedor está sujeito a estes Termos do Marketplace e a quaisquer taxas aplicáveis, e pode exigir que você concorde com os termos adicionais conforme fornecidos pelo licenciador terceirizado desse Produto do Desenvolvedor (o "Fornecedor do Produto"). Seu uso do GitHub Models está sujeito aos [Termos do GitHub para Produtos e Recursos Adicionais](/pt/site-policy/github-terms/github-terms-for-additional-products-and-features).

Ao usar o Marketplace, você concorda com estes Termos do Marketplace.

Data de início de vigência: 27 de abril de 2026

[A. Termos de Serviço do GitHub.com](#a-githubcoms-terms-of-service)
----------

O Marketplace é fornecido pelo GitHub e é regido por estes Termos do Marketplace combinados com seu contrato principal conosco — os [Termos de Serviço do GitHub](/pt/site-policy/github-terms/github-terms-of-service) ou o Contrato de Cliente do GitHub, ou os [Termos de Serviço Corporativos do GitHub](/pt/site-policy/github-terms/github-corporate-terms-of-service) ou outro contrato herdado do GitHub, ou um contrato de licenciamento por volume da Microsoft. Se você configurar os Produtos do desenvolvedor para funcionar com uma ou mais contas no site GitHub.com, seu uso dos Produtos do desenvolvedor também será regido pelos Termos aplicáveis do GitHub. Quaisquer termos em maiúsculas não definidos neste documento serão definidos em seus termos aplicáveis do GitHub.

Você não pode usar um Produto de Desenvolvedor para violar seus Termos do GitHub aplicáveis. Muitos desses produtos do desenvolvedor são usados exclusivamente para executar tarefas automatizadas. Além disso, vários Usuários podem direcionar as ações de um Produto Desenvolvedor. No entanto, se você comprar e/ou configurar um Produto de Desenvolvedor em sua conta, ou for proprietário de uma conta com um Produto de Desenvolvedor integrado, você será responsável pelas ações do Produto de Desenvolvedor que são realizadas em sua conta ou por meio dela.

[B. Requisitos de Uso](#b-use-requirements)
----------

Para usar o Marketplace, você deve ter 13 anos de idade ou mais (se você mora nos Estados Unidos; se você mora em outro país, você deve cumprir as leis de idade mínima do seu país), ter uma conta GitHub válida e ter concordou com os Termos aplicáveis do GitHub e estes Termos do Marketplace.

Se você concorda com estes Termos do Marketplace em nome de uma empresa, organização ou outra entidade legal, você declara que tem autoridade para vincular essa entidade, suas afiliadas e todos os usuários que acessam o Marketplace em seu nome a estes Termos do Marketplace. Se você não tiver autoridade, não deverá aceitar estes Termos do Marketplace e não poderá usar os serviços do Marketplace.

[C. Produtos para desenvolvedores e provedores de produtos](#c-developer-products-and-product-providers)
----------

Se você instalar e/ou comprar um produto do desenvolvedor, estará comprando os produtos do desenvolvedor do GitHub e deverá fazer os pagamentos relacionados diretamente ao GitHub. No entanto, você está recebendo acesso e os direitos de uso desse Produto de Desenvolvedor de um Provedor de Produto, não do GitHub (a menos que seja um Produto de Desenvolvedor de propriedade do GitHub). O Provedor de Produto é o único responsável pelo Produto do Desenvolvedor que fornece, pelo conteúdo nele contido e por quaisquer reivindicações que você ou qualquer outra parte possa ter em relação a esse Produto do Desenvolvedor ou seu uso desse Produto do Desenvolvedor.

Não somos parte do contrato entre você e o Provedor do Produto com relação a esse Produto Desenvolvedor. Não somos responsáveis por esse Produto do Desenvolvedor, pelo conteúdo nele contido ou por quaisquer reivindicações que você ou qualquer outra parte possa ter em relação a esse Produto do Desenvolvedor ou ao seu uso desse Produto do Desenvolvedor. No entanto, somos um terceiro beneficiário do contrato entre você e o Provedor de Produto para cada Produto do Desenvolvedor, e teremos o direito (e será considerado como tendo aceitado o direito) de fazer valer esse contrato contra você como terceiro beneficiário.

[D. Pagamento, Cronograma de Cobrança e Cancelamento](#d-payment-billing-schedule-and-cancellation)
----------

Todos os pagamentos para produtos do desenvolvedor passarão pelo GitHub. Os termos do seu pagamento e as taxas serão regidos pela [Seção L. Pagamento](/pt/site-policy/github-terms/github-terms-of-service#l-payment) ou pela seção análoga de seus Termos aplicáveis do GitHub. Ao usar o Marketplace, você concorda em pagar ao GitHub qualquer cobrança incorrida em relação à compra do Produto do Desenvolvedor. Cada compra é um contrato eletrônico entre você e o GitHub, e você e o Provedor do Produto. Você é responsável por nos fornecer um meio de pagamento válido para compras de Produtos do Desenvolvedor. Se você estiver comprando apenas Produtos de Desenvolvedor gratuitos, não será necessário fornecer informações de pagamento.

**Cronograma de Cobrança; Sem Reembolsos.** Seu cronograma de pagamento é determinado pelo cronograma de pagamento que você escolheu quando criou sua conta do GitHub (por exemplo, gratuito, mensal, anual). Para planos de pagamento mensal ou anual, as compras do Marketplace são cobradas antecipadamente mensalmente ou anualmente, respectivamente, e não são reembolsáveis. Não haverá reembolsos ou créditos por meses parciais de serviço, reembolsos de downgrade ou reembolsos por meses não utilizados; no entanto, o serviço permanecerá ativo durante o período de cobrança pago. Se você deseja cancelar os serviços do Produto do Desenvolvedor, pode fazê-lo acessando suas Configurações na barra de navegação global na parte superior da tela.

Se você tiver alguma dúvida, preocupação ou controvérsia em relação à cobrança, entre em contato conosco por meio do [Portal de suporte do GitHub](https://support.github.com/).

[E. Seus dados e a política de privacidade do GitHub](#e-your-data-and-githubs-privacy-policy)
----------

**Privacidade**. Quando você seleciona ou usa um Produto do Desenvolvedor, o GitHub pode compartilhar determinadas Informações Pessoais (conforme definido na [Política de Privacidade do GitHub](/pt/site-policy/privacy-policies/github-general-privacy-statement)) com o Provedor de Produtos (se tais Informações Pessoais forem recebidas de você) para fornecer o Produto do Desenvolvedor, independentemente de suas configurações de privacidade. Dependendo dos requisitos do produto do desenvolvedor que você escolher, o GitHub pode compartilhar apenas o nome da sua conta, ID e endereço de e-mail principal ou acesso ao conteúdo em seus repositórios, incluindo a capacidade de ler e modificar seus dados privados. Você poderá visualizar o escopo das permissões que o Produto Desenvolvedor está solicitando e aceitá-las ou negá-las ao conceder autorização via OAuth.

Se você deixar de usar o Produto do Desenvolvedor e revogar o acesso por meio das configurações da sua conta, o Provedor do Produto não poderá mais acessar sua conta. O Provedor de Produtos é responsável por excluir suas Informações Pessoais de seus sistemas dentro de sua janela definida. Entre em contato com o Provedor do Produto para garantir que sua conta foi encerrada corretamente.

**Segurança de dados e aviso de isenção de responsabilidade de privacidade.** Quando você seleciona ou usa um Produto do Desenvolvedor, a segurança do Produto do Desenvolvedor e a custódia de seus dados, incluindo suas Informações Pessoais (se houver), são de responsabilidade do Provedor do Produto. Você é responsável por entender as considerações de segurança e privacidade da seleção ou uso do Produto Desenvolvedor para sua própria segurança e risco de privacidade e considerações de conformidade.

[F. Direitos aos produtos do desenvolvedor](#f-rights-to-developer-products)
----------

Os direitos concedidos a você para usar qualquer Produto do Desenvolvedor são pessoais e não são transferíveis a terceiros, como seus usuários finais. Quaisquer direitos de fornecer ou revender Produtos do Desenvolvedor a terceiros devem ser concedidos diretamente pelo Provedor do Produto.

[G. Atualizações para produtos do desenvolvedor](#g-updates-to-developer-products)
----------

De tempos em tempos, GitHub.com pode verificar com servidores remotos (hospedados pelo GitHub ou por terceiros) as atualizações disponíveis para os produtos do desenvolvedor, incluindo, mas não limitado a, correções de bugs ou funcionalidades aprimoradas. Você concorda que tais atualizações serão automaticamente solicitadas, baixadas e instaladas sem aviso prévio.

[H. Bloqueio de produto do desenvolvedor](#h-developer-product-blocking)
----------

O GitHub pode bloquear um Produto de Desenvolvedor de nossos servidores ou desabilitar sua funcionalidade por motivos legais ou de política. No caso de precisarmos bloquear ou desabilitar um Produto do Desenvolvedor, trabalharemos com o Provedor do Produto para notificar os usuários afetados.

[I. Isenção de responsabilidade; Limitação de responsabilidade; Liberação e Indenização](#i-disclaimer-limitation-of-liability-release-and-indemnification)
----------

**Isenção de Responsabilidade**. Seu uso do Marketplace e de quaisquer Produtos do Desenvolvedor obtidos por meio do Marketplace é por sua conta e risco. Exceto conforme expressamente declarado, o GitHub fornece Produtos de Marketplace e Desenvolvedores "COMO ESTÃO" e "CONFORME DISPONÍVEIS". O GitHub não oferece ou implica quaisquer garantias ou compromissos sobre o Marketplace e os Produtos do Desenvolvedor, incluindo, mas não se limitando à funcionalidade específica disponível por meio dos Produtos do Marketplace e do Desenvolvedor, sua confiabilidade, disponibilidade ou capacidade de atender às suas necessidades.

Reservamo-nos o direito de, a qualquer momento e de tempos em tempos, modificar ou descontinuar, temporária ou permanentemente, o Marketplace (ou qualquer parte dele) com ou sem aviso prévio.

**Limitação de responsabilidade.** Você entende e concorda que o GitHub não será responsável perante você nem qualquer terceiro por lucros cessantes, perda de uso, reputação ou dados, nem por quaisquer danos incidentais, indiretos, especiais, consequenciais ou exemplares, independentemente de como surjam, que resultem: (i) do seu uso ou incapacidade de usar o Marketplace ou quaisquer Produtos do Desenvolvedor; (ii) de qualquer modificação, alteração de preço, suspensão ou descontinuação do Marketplace ou Produtos do Desenvolvedor; (iii) do Marketplace em geral ou do software ou de sistemas que disponibilizam o Marketplace; (iv) do acesso não autorizado ou de alterações de suas transmissões ou dados; (v) de declarações ou conduta de qualquer terceiro, Provedor de Produtos ou Produto do Desenvolvedor no Marketplace; (vi) de quaisquer outras interações do usuário que você inserir ou receber por meio do uso do Marketplace; ou (vii) de qualquer outro assunto relacionado ao Marketplace.

**Isenção e Ressarcimento.** Se você tiver uma disputa com um ou mais Provedores de Produtos, você concorda em liberar o GitHub de todas e quaisquer reclamações, demandas e danos (reais e consequentes) de todo tipo e natureza, conhecidos e desconhecidos, decorrentes ou de alguma forma relacionados com tais disputas.

Você concorda em nos indenizar, nos defender e nos isentar de todas e quaisquer reivindicações, responsabilidades e despesas, incluindo honorários advocatícios, decorrentes do uso do Marketplace, incluindo, entre outros, sua violação destes Termos do Marketplace, desde que o GitHub (1) forneça imediatamente uma notificação por escrito da reclamação, demanda, processo ou processo; (2) dá a você o controle exclusivo da defesa e do acordo da reclamação, demanda, processo ou processo (desde que você não possa resolver qualquer reclamação, demanda, processo ou processo, a menos que o acordo libere incondicionalmente o GitHub de todas as responsabilidades); e (3) fornece a você toda a assistência razoável, às suas custas.

[J. Miscelânea](#j-miscellanea)
----------

1. **Lei Aplicável.** Você concorda que estes Termos do Marketplace e seu uso dos Produtos do desenvolvedor são regidos pela lei da Califórnia e qualquer disputa relacionada aos Produtos do desenvolvedor deve ser levada a um tribunal de jurisdição competente localizado em ou próximo a San Francisco, Califórnia.

2. **Impossibilidade de Cessão.** O GitHub pode atribuir ou delegar estes Termos do Marketplace e/ou a [Política de Privacidade do GitHub](/pt/site-policy/privacy-policies/github-general-privacy-statement), no todo ou em parte, a qualquer pessoa ou entidade, a qualquer momento, com ou sem o seu consentimento. Você não pode atribuir ou delegar quaisquer direitos ou obrigações sob os Termos do Marketplace ou a Declaração de Privacidade sem nosso consentimento prévio por escrito, e qualquer atribuição e delegação não autorizada por você é nula.

3. **Autonomia das Cláusulas, Impossibilidade de Renúncia e Sobrevivência.** Se qualquer parte destes Termos do Marketplace for considerada inválida ou inexequível, essa parte dos Termos do Marketplace será interpretada para refletir a intenção original das partes. As partes remanescentes permanecerão em pleno vigor e efeito. O não exercício ou a aplicação por parte do GitHub de qualquer direito ou cláusula destes Termos do Marketplace não constituirá renúncia desse direito ou cláusula. Nossos direitos sob estes Termos do Marketplace sobreviverão a qualquer rescisão destes Termos do Marketplace.

4. **Ausência de Modificações; Acordo Completo.** Estes Termos do Marketplace só podem ser modificados por uma emenda por escrito assinada por um representante autorizado do GitHub ou pela publicação pelo GitHub de uma versão revisada. Estes Termos do Marketplace, juntamente com a [Política de Privacidade do GitHub](/pt/site-policy/privacy-policies/github-general-privacy-statement), representam a declaração completa e exclusiva do contrato celebrado entre você e nós. Estes Termos do Marketplace substituem qualquer proposta ou acordo prévio oral ou escrito e quaisquer outras comunicações entre você e o GitHub relacionadas ao assunto destes termos.

5. **Títulos da Seção.** Ao longo destes Termos do Marketplace, cada seção inclui títulos dos seguintes termos e condições. Estes títulos de seção não são juridicamente vinculativos.

6. **Políticas de Licença do GitHub.** Estes Termos do Marketplace são licenciados segundo esta [Licença Creative Commons Zero](https://creativecommons.org/publicdomain/zero/1.0/). Para obter detalhes, consulte o [repositório de políticas do site](https://github.com/github/site-policy#license).

7. **Entre em contato conosco.** Dúvidas sobre os Termos do Marketplace? Entre em contato conosco por meio do [Portal de suporte do GitHub](https://support.github.com/).
