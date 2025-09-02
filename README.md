# Formulário de Cadastro

## Descrição

Este é um projeto de um formulário de cadastro de usuário simples, desenvolvido com HTML, CSS e JavaScript. O formulário inclui validação de campos e integração com a API ViaCEP para preenchimento automático do endereço a partir do CEP.
<img width="1365" height="608" alt="image" src="https://github.com/user-attachments/assets/e2b7f9d1-6c9e-472d-a710-d59dfd5d5654" />

[Vercel](https://cadastro-usuario-six.vercel.app/ "Acessar Formulário")


## Funcionalidades

- **Formulário de Cadastro:** Coleta de informações do usuário, como nome, sobrenome, e-mail, senha e endereço.
- **Validação de Campos:** Todos os campos do formulário são validados antes do envio, garantindo que os dados estejam no formato correto.
- **Preenchimento Automático de Endereço:** Ao inserir o CEP, o formulário busca e preenche automaticamente os campos de rua, bairro, cidade e estado, utilizando a API [ViaCEP](https://viacep.com.br/ "Abrir Documentação da API").
- **Interface Responsiva:** O layout do formulário se adapta a diferentes tamanhos de tela, graças ao uso do framework Bootstrap.
- **Modal de Sucesso:** Após o envio bem-sucedido do formulário, uma mensagem de sucesso é exibida em um modal.

## Estrutura de Arquivos

O projeto está organizado da seguinte forma:

```
public_html/
├── index.html       # Estrutura principal do formulário
├── styles.css       # Estilos personalizados
├── script.js        # Lógica para a API ViaCEP
└── validation.js    # Lógica para validação do formulário
```

- **`index.html`**: Contém a estrutura HTML do formulário, com todos os campos necessários para o cadastro.
- **`styles.css`**: Arquivo CSS para estilizações adicionais e personalizadas, complementando o Bootstrap.
- **`script.js`**: Contém o código JavaScript responsável por fazer a requisição à API ViaCEP e preencher os campos de endereço.
- **`validation.js`**: Contém o código JavaScript (utilizando jQuery) para validar os campos do formulário antes do envio.

## Como Utilizar

1.  Clone ou faça o download deste repositório.
2.  Abra o arquivo `public_html/index.html` em seu navegador de preferência.
3.  Preencha os campos do formulário.
4.  Ao digitar um CEP válido e sair do campo, os campos de endereço serão preenchidos automaticamente.
5.  Clique no botão "Cadastrar" para submeter o formulário. Se todos os campos estiverem preenchidos corretamente, você verá uma mensagem de sucesso.

## Dependências

- [Bootstrap](https://getbootstrap.com/)
- [jQuery](https://jquery.com/)
- [Popper.js](https://popper.js.org/)

As dependências são incluídas no `index.html` através de CDN.

## API Utilizada

- **ViaCEP**: API gratuita para consulta de CEPs de todo o Brasil. Para mais informações, acesse [https://viacep.com.br/](https://viacep.com.br/).
