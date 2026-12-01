# Regras do Projeto — MVP de Aluguel Expresso de Vestidos e Bolsas

## Objetivo
Criar um marketplace mobile-first (desenhado primeiro para tela de celular) onde mulheres anunciam vestidos e bolsas e outras mulheres alugam por 2 ou 3 dias, com entrega em menos de 3 horas.

## Stack Técnica
- Next.js (App Router), TypeScript e Tailwind CSS.
- Nesta primeira fase do MVP, salve os novos anúncios e pedidos no localStorage do navegador junto com uma lista inicial de 8 peças pré-cadastradas (vestidos e bolsas), para que tudo funcione imediatamente sem depender de configuração externa.

## Regras de Negócio Obrigatórias
1. Categorias: Apenas "Vestidos" e "Bolsas".
2. Período de aluguel: Apenas botões de escolha rápida para "2 dias" ou "3 dias", recalculando o valor total na hora.
3. Entrega em menos de 3 horas: Na página da peça, deve haver um campo para a cliente digitar o bairro ou CEP e verificar se tem entrega expressa em menos de 3 horas.
4. Fluxo de Anunciar: Formulário simples em 3 etapas para cadastrar uma peça (fotos, detalhes/tamanho/bairro e preço para 2 e 3 dias).
5. Checkout Enxuto: Pede nome, WhatsApp, CPF, endereço de entrega e aceite dos termos de caução/danos. Finaliza gerando um código Pix Copia e Cola e um botão verde que abre o WhatsApp com o resumo do pedido pronto para enviar.

## Estética
Visual limpo, elegante e moderno (estilo boutique/editorial de moda), fundo claro, fotos verticais, botões grandes e fáceis de clicar com o polegar no celular.
