# Carousel jQuery

Essa é uma página de captação de clientes pra venda de carros: um carrossel com fotos de Porsche, BMW e Ford lá em cima, e embaixo um formulário pra pessoa deixar nome, e-mail, telefone, CPF e endereço pra ser contatada.

Foi aqui que eu tirei a teoria do papel e vi como plugin de jQuery funciona na prática. Entendi que o Slick Carousel (e plugins em geral) só fazem alguma coisa depois que o jQuery já carregou na página, então a ordem dos scripts no HTML importa muito mais do que eu imaginava. Também usei o jQuery Mask pra formatar telefone, CPF e CEP enquanto a pessoa digita, e o jQuery Validate pra garantir que ninguém envie o formulário com campo vazio ou e-mail errado. No fim, deu pra sentir na prática a diferença entre só validar visualmente e realmente impedir um envio inválido.

Tecnologias e ferramentas: HTML, CSS, jQuery, Slick Carousel, jQuery Mask Plugin e jQuery Validate.
