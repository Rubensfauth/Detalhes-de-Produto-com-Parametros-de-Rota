# Detalhes-de-Produto-com-Parametros-de-Rota

Descrição

Objetivo: Utilizar parâmetros de rota para exibir informações dinâmicas e navegação programática.

Neste exercicio iremos expandir funcionalidade do exercicio 2. Crie uma nova rota /produtos/:id para exibir detalhes de um produto específico. Na HomePage, crie uma lista de produtos (pode ser um array de objetos simples). Cada item da lista deve ter um link para sua página de detalhes. Na ProductDetailPage, use useParams para obter o id do produto e exiba-o. Adicione um botão na ProductDetailPage que, ao ser clicado, navegue de volta para a HomePage usando useNavigate.

Checklist

Adicione a rota /produtos/:id no App.jsx.

Crie o componente ProductDetailPage que usa useParams.

Na HomePage, crie um array de produtos e renderize-os com links para /produtos/:id

No ProductDetailPage, adicione um botão que usa useNavigate para voltar à HomePage

Teste a navegação para os detalhes do produto e o retorno.
