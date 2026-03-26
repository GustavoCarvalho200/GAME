# GAME
Gustavo Carvalho e Thiago Sawada
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <stdlib.h>

int main(int argc, char *argv[]) {
    int opcao = -1;
    char resposta;
    char start[50];
    int jogar_novamente = 1;
    int y1, y2, jogador_1, jogador_2, caixa_escolhida, cobra, botao, fim_rodada, jogador_que_comeca;
    int sorteio;
    int acao;
    int furia_j1_g1 = 1, furia_j1_g2 = 1;
    int viva_j1_g1 = 1,  viva_j1_g2 = 1;
    int furia_j2_g1 = 1, furia_j2_g2 = 1;
    int viva_j2_g1 = 1,  viva_j2_g2 = 1;
    int escolha_acao, gosma_escolhida, alvo_escolhido, pontos;
    int forca_atk;
    int jogador_atual;
    int f_atual;
    
        // --- MENU DO JOGO ---
     while (opcao != 0) {
do {
        printf("\n====================\n");
        printf("\tMINI GAME\n");
        printf("====================\n");
        printf("JOGO DO MILHAO: 1\n");
        printf("COBRA NA CAIXA: 2\n");
        printf("GOUSMAR WAR:    3\n");
        printf("====================\n");
        printf("Digite aqui: ");

        if (scanf("%d", &opcao) != 1) {
            printf("\n[ERRO] Voce digitou uma letra! Por favor, digite um numero de 1 a 3.\n");
            while (getchar() != '\n'); // FUNCAO PARA AJUDAR A REPITIR O QUANDO O USUARIO DIGITAR LETRA NO LUGAR ONDE É PRECISO                             DIGITAR NUMERO   while (getchar() != '\n')
            opcao = -1;
            continue;
        }

        if (opcao < 1 || opcao > 3) { // impondo um "limite", nesse caso se o jogador digitar um numero menor que 1 e maior que 3,                          no terminal aparecera  este printf
            printf("\n[ERRO] Opcao invalida! Digite apenas 1, 2 ou 3.\n");
        }

    } while (opcao < 1 || opcao > 3);   // caso o usuario digite uma letra, o menu vai repetir
    if (opcao == 0) break;

    if (opcao == 1) {
        do{
        printf("\n<<<< BEM VINDO AO JOGO DO MILHAO >>>>\n");

        // --- PRIMEIRA PERGUNTA ---
            printf("\nPergunta 1: Quantos gatos o professor Girotto tem?\n");
            printf("a) 3\nb) 4\nc) 2\nd) 1\n");
            printf("Sua resposta: ");
            scanf(" %c", &resposta);

            if (resposta == 'a' || resposta == 'A') {
                printf("\n[CORRETO] Parabens! Voce acertou!\n");
            } else {
                printf("\n[ERRADO] resposta correta e a A\n");
            }
       

        // --- SEGUNDA PERGUNTA ---
            printf("\nPergunta 2: Qual a cor do cavalo branco de Napoleao?\n");
            printf("a) Marrom\nb) Branco\nc) Preto\nd) Cinza\n");
            printf("Sua resposta: ");
            scanf(" %c", &resposta);

            if (resposta == 'b' || resposta == 'B') {
                printf("\n[CORRETO] Voce e um genio!\n");
            } else {
                printf("\n[ERRADO] Pense um pouco mais... a resposta e a B\n");
            }
        

        // --- TERCEIRA PERGUNTA ---
        
            printf("\nPergunta 3: Qual a funcao que permite a leitura de dados do usuario?\n");
            printf("a) printf\nb) main\nc) scanf\nd) include\n");
            printf("Sua resposta: ");
            scanf(" %c", &resposta);

            if (resposta == 'c' || resposta == 'C') {
                printf("\n[CORRETO] Exatamente!\n");
            } else {
                printf("\n[ERRADO] a resposta e C\n");
            }
        

        // --- QUARTA PERGUNTA ---
            printf("\nPergunta 4: O que e a funcao 'void'?\n");
            printf("a) Uma funcao que nao retorna nenhum valor\n");
            printf("b) Uma funcao que gera numeros aleatorios\n");
            printf("c) Uma variavel de texto\n");
            printf("d) O comando para fechar o programa\n");
            printf("Sua resposta: ");
            scanf(" %c", &resposta);

            if (resposta == 'a' || resposta == 'A') {
                printf("\n[CORRETO] Isso mesmo! Void significa vazio.\n");
            } else {
                printf("\n[ERRADO] voce errou, a resposta e a A\n");
            }
        
        
        //--- QUINTA PERGUNTA ---
                    printf("\nPergunta 5: Quem e o pai da Ciencia da Computacao?\n");
                    printf("a) James Gosling\n");
                    printf("b) Donald D. Chamberlin\n");
                    printf("c) Kathleen Booth\n");
                    printf("d) Alan Turing\n");
                    printf("Sua resposta: ");
                    scanf(" %c", &resposta);

                    if (resposta == 'd' || resposta == 'D') {
                        printf("\n[CORRETO] Alan Turing, mestre da criptografia e computacao!\n");
                    } else {
                        printf("\n[ERRADO] resposta correta D\n");
                    }
                

                // apenas parabenização do jogador
        printf("\n========================================");
                printf("\n  PARABENS! Voce venceu o Jogo do Milhao!");
                printf("\n========================================\n");
               printf("\n(2=voltar ao menu / 1=sim / 0=nao): ");
                scanf("%d", &jogar_novamente);
                if (jogar_novamente == 0) {
                    opcao = 0;
                    break;
                }
                if (jogar_novamente == 2) break;

            } while (jogar_novamente == 1);
        }
        
        
    
                
                
    

            
            else if (opcao == 2) {
            do {
                printf("\n<<<<<<<<<<<<<<<<<BEM VINDO AO COBRA NA CAIXA>>>>>>>>>>>>>>>>>>>>>>\n");
                printf(" TUMBA DA SERPENTE\n\n");
                printf("voce entrou em uma tumba e agora precisa sair, escolha uma das caixas e ache o botao.\n");
                printf("Mas tome cuidado pois essa tumba esta cheia de serpentes e uma delas pode estar em uma dessas caixas\n");
                printf("personagens:\n1=Saraiva\n2=Pedro\n3=Rodrigo\n4=Isabella\n5=Luna\n6=Carlos\n7=Felipe\n");

                
                do {
                    printf("escolha o seu personagem (jogador 1): ");
                    scanf("%d", &y1);
                        if(y1 == 1) {
                printf("personagem selecionado:Saraiva\n\n");
                }
                else if(y1 == 2) {
                    printf("personagem selecionado:Pedro\n\n");
                }
                else if(y1 == 3) {
                printf("personagem selecionado:Rodrigo\n\n");
                }
                else if(y1 == 4) {
                printf("personagem selecionado:Isabella\n\n");
                }
                else if(y1 == 5) {
                printf("personagem selecionado:Luna\n\n");
                }
                else if(y1 == 6) {
                printf("personagem selecionado:Carlos\n\n");
                }
                else if(y1 == 7) {
                printf("personagem selecionado:Felipe\n\n");
                }
                    if (y1 < 1 || y1 > 7) printf("Personagem invalido. Escolha entre 1-7.\n");
                } while (y1 < 1 || y1 > 7);

                
                do {
                    printf("escolha o seu personagem (jogador 2): ");
                    scanf("%d", &y2);
                        if(y1 == 1) {
                printf("personagem selecionado:Saraiva\n\n");
                }
                else if(y1 == 2) {
                printf("personagem selecionado:Pedro\n\n");
                }
                else if(y1 == 3) {
                printf("personagem selecionado:Rodrigo\n\n");
                }
                else if(y1 == 4) {
                printf("personagem selecionado:Isabella\n\n");
                }
                else if(y1 == 5) {
                printf("personagem selecionado:Luna\n\n");
                }
                else if(y1 == 6) {
                printf("personagem selecionado:Carlos\n\n");
                }
                else if(y1 == 7) {
                printf("personagem selecionado:Felipe\n\n");
                }
                    if (y1 == y2) printf("personagem indisponivel. Escolha outro.\n");
                    else if (y2 < 1 || y2 > 7) printf("Personagem invalido.\n");
                } while (y1 == y2 || y2 < 1 || y2 > 7);

                jogador_1 = y1;
                jogador_2 = y2;

                srand(time(NULL));
                sorteio = rand() % 2;
                printf("\nsorteando quem comeca...\n");
                jogador_que_comeca = (sorteio == 0) ? 1 : 2;
                printf("o jogador %d comeca\n\n", jogador_que_comeca);

                fim_rodada = 0;
                while (fim_rodada == 0) {
                    
                    cobra = rand() % 5;
                    do {
                        botao = rand() % 5;
                    } while (botao == cobra);

                    printf("\nVEZ DO JOGADOR %d\n", jogador_que_comeca);
                    printf("escolha uma das 5 caixas(0-4): ");
                    scanf("%d", &caixa_escolhida);

                    if (caixa_escolhida < 0 || caixa_escolhida > 4) {
                        printf("==OPCAO INVALIDA== escolha uma caixa de 0 a 4.\n\n");
                    }
                    else if (caixa_escolhida == cobra) {
                        printf("ssssssss, uma cobra te ataca, o jogador %d perdeu!\n", jogador_que_comeca);
                        printf("VOCE PERDEU!\n");
                        fim_rodada = 1;
                    }
                    else if (caixa_escolhida == botao) {
                        printf("voce achou o botao, o jogador %d ganhou!\n", jogador_que_comeca);
                        printf("VOCE GANHOU!\n\n");
                        fim_rodada = 1;
                    }
                    else if(caixa_escolhida < 0 || caixa_escolhida > 4) {
                    printf("==OPCAO INVALIDA==\n\n");
                    fim_rodada = 0;
                    }
                    else {
                        printf("caixa vazia, o templo se move e embaralha as caixas\n\n");
                        jogador_que_comeca = (jogador_que_comeca == 1) ? 2 : 1;
                        printf("Agora e a vez do outro jogador!\n");
                    }
                }

                printf("\nDeseja jogar novamente? (2=voltar ao menu / 1=sim / 0=nao): ");
                scanf("%d", &jogar_novamente);
               if (jogar_novamente == 0) {
                    opcao = 0;
                    break;
                }
                if (jogar_novamente == 2) break;

            } while (jogar_novamente == 1);
        }
            
            
            
              
        else if (opcao == 3) {
            do{
              furia_j1_g1 = 1;
            furia_j1_g2 = 1;
            viva_j1_g1 = 1;
            viva_j1_g2 = 1;
            furia_j2_g1 = 1;
            furia_j2_g2 = 1;
            viva_j2_g1 = 1;
            viva_j2_g2 = 1;
            
            printf("\nBEM VINDO AO GOUSMAR BAR\n");
            srand(time(NULL));
    jogador_atual = (rand() % 2 == 0) ? 1 : 2;

    while ((viva_j1_g1 || viva_j1_g2) && (viva_j2_g1 || viva_j2_g2)) {
        printf("\n==============================\n");
        printf("J1: G1[%d] %s | G2[%d] %s\n", furia_j1_g1, (viva_j1_g1 ? "VIVA" : "MORTO"), furia_j1_g2, (viva_j1_g2 ? "VIVA" : "MORTO"));
        printf("J2: G1[%d] %s | G2[%d] %s\n", furia_j2_g1, (viva_j2_g1 ? "VIVA" : "MORTO"), furia_j2_g2, (viva_j2_g2 ? "VIVA" : "MORTO"));
        printf("==============================\n");

        do {
            printf("\n>>>>>> VEZ DO JOGADOR %d <<<<<<\n", jogador_atual);
            printf("1. Atacar oponente\n2. Dividir furia\nEscolha: ");
            scanf("%d", &opcao);
            if(opcao > 2 || opcao < 1)
             printf("OPCAO INVALIDA\n");
        } while(opcao > 2 || opcao < 1);

        if(opcao == 1) {
            
            do {
                printf("Escolha sua Gosma (1 ou 2): ");
                scanf("%d", &gosma_escolhida);
                if(gosma_escolhida < 1 || gosma_escolhida > 2)
                printf("OPCAO INVALIDA\n");
                else if((jogador_atual == 1 && gosma_escolhida == 1 && !viva_j1_g1) ||
                        (jogador_atual == 1 && gosma_escolhida == 2 && !viva_j1_g2) ||
                        (jogador_atual == 2 && gosma_escolhida == 1 && !viva_j2_g1) ||
                        (jogador_atual == 2 && gosma_escolhida == 2 && !viva_j2_g2)) {
                    printf("ERRO: Sua gosma esta MORTA!\n");
                    gosma_escolhida = 0;
                }
            } while(gosma_escolhida < 1 || gosma_escolhida > 2);

            
            do {
                printf("Escolha o alvo no inimigo (1 ou 2): ");
                scanf("%d", &alvo_escolhido);
                
                if(alvo_escolhido < 1 || alvo_escolhido > 2) {
                    printf("ALVO INVALIDO\n");
                } else {
                    
                    if (jogador_atual == 1) {
                        if ((alvo_escolhido == 1 && !viva_j2_g1) || (alvo_escolhido == 2 && !viva_j2_g2)) {
                            printf("ERRO: Alvo ja explodiu! Escolha outro.\n");
                            alvo_escolhido = 0;
                        }
                    } else {
                        if ((alvo_escolhido == 1 && !viva_j1_g1) || (alvo_escolhido == 2 && !viva_j1_g2)) {
                            printf("ERRO: Alvo ja explodiu! Escolha outro.\n");
                            alvo_escolhido = 0;
                        }
                    }
                }
            } while(alvo_escolhido < 1 || alvo_escolhido > 2);

           
            if(jogador_atual == 1) {
                forca_atk = (gosma_escolhida == 1) ? furia_j1_g1 : furia_j1_g2;
                if(alvo_escolhido == 1) {
                    furia_j2_g1 = furia_j2_g1 + forca_atk;
                    if (furia_j2_g1 > 5) {
                    viva_j2_g1 = 0;
                    furia_j2_g1 = 0;
                     printf("G1 do J2 explodiu!\n"); }
                } else {
                    furia_j2_g2 = furia_j2_g2 + forca_atk;
                    if (furia_j2_g2 > 5) {
                    viva_j2_g2 = 0;
                    furia_j2_g2 = 0;
                    printf("G2 do J2 explodiu!\n"); }
                }
            } else {
                forca_atk = (gosma_escolhida == 1) ? furia_j2_g1 : furia_j2_g2;
                if(alvo_escolhido == 1) {
                    furia_j1_g1 = furia_j1_g1 + forca_atk;
                    if(furia_j1_g1 > 5) {
                    viva_j1_g1 = 0;
                    furia_j1_g1 = 0;
                    printf("G1 do J1 explodiu!\n"); }
                } else {
                    furia_j1_g2 = furia_j1_g2 + forca_atk;
                    if(furia_j1_g2 > 5) {
                    viva_j1_g2 = 0;
                    furia_j1_g2 = 0;
                    printf("G2 do J1 explodiu!\n"); }
                }
            }
        } else {
            
            do {
                printf("Qual gosma vai doar pontos? ");
                scanf("%d", &gosma_escolhida);
                f_atual = (jogador_atual == 1) ?
                     (gosma_escolhida == 1 ? furia_j1_g1 : furia_j1_g2) :
                     (gosma_escolhida == 1 ? furia_j2_g1 : furia_j2_g2);
                     if(f_atual  <= 1) {
                         printf("essa gosma so tem 1 furia, IMPOSSIVEL DOAR\n");
                    gosma_escolhida = 0;
                       continue;
                    }
                if (gosma_escolhida < 1 || gosma_escolhida > 2)
                printf("OPCAO INVALIDA\n");
                else if ((jogador_atual == 1 && gosma_escolhida == 1 && !viva_j1_g1) ||
                    (jogador_atual == 1 && gosma_escolhida == 2 && !viva_j1_g2) ||
                    (jogador_atual == 2 && gosma_escolhida == 1 && !viva_j2_g1) ||
                    (jogador_atual == 2 && gosma_escolhida == 2 && !viva_j2_g2)) {
                    printf("Erro: Gosmas mortas nao podem doar pontos!\n");
                    gosma_escolhida = 0;
                }
            } while(gosma_escolhida < 1 || gosma_escolhida > 2);

            f_atual = (jogador_atual == 1) ?
                      (gosma_escolhida == 1 ? furia_j1_g1 : furia_j1_g2) :
                      (gosma_escolhida == 1 ? furia_j2_g1 : furia_j2_g2);

            do {
                printf("Quantos pontos deseja doar (Max %d)? ", f_atual);
                scanf("%d", &pontos);
                if (pontos > f_atual || pontos <= 0)
                printf("VALOR INVALIDO\n");
            } while (pontos > f_atual || pontos <= 0);

            if (jogador_atual == 1) {
                if (gosma_escolhida == 1) {
                    furia_j1_g1 = furia_j1_g1 - pontos;
                    furia_j1_g2 = furia_j1_g2 + pontos;
                    if (viva_j1_g2 == 0 && furia_j1_g2 > 0) {
                    viva_j1_g2 = 1;
                    printf("G2 reviveu!\n"); }
                    if (furia_j1_g2 > 5) {
                    viva_j1_g2 = 0;
                    furia_j1_g2 = 0; }
                } else {
                    furia_j1_g2 -= pontos; furia_j1_g1 = furia_j1_g1 + pontos;
                    if (viva_j1_g1 == 0 && furia_j1_g1 > 0) {
                    viva_j1_g1 = 1;
                    printf("G1 reviveu!\n"); }
                    if (furia_j1_g1 > 5) {
                    viva_j1_g1 = 0;
                    furia_j1_g1 = 0; }
                }
            } else {
                if (gosma_escolhida == 1) {
                    furia_j2_g1 = furia_j2_g1 - pontos;
                    furia_j2_g2 = furia_j2_g2 + pontos;
                    if (viva_j2_g2 == 0 && furia_j2_g2 > 0) {
                    viva_j2_g2 = 1;
                    printf("G2 reviveu!\n"); }
                    if (furia_j2_g2 > 5) {
                    viva_j2_g2 = 0;
                    furia_j2_g2 = 0; }
                } else {
                    furia_j2_g2 = furia_j2_g2 - pontos;
                    furia_j2_g1 = furia_j2_g1 + pontos;
                    if (viva_j2_g1 == 0 && furia_j2_g1 > 0) {
                    viva_j2_g1 = 1;
                    printf("G1 reviveu!\n"); }
                    if (furia_j2_g1 > 5) {
                    viva_j2_g1 = 0; furia_j2_g1 = 0; }
                }
            }
        }
        
        jogador_atual = (jogador_atual == 1) ? 2 : 1;
    }

    
            if (!viva_j1_g1 && !viva_j1_g2) {
            printf("\nO JOGADOR 2 VENCEU!\n"); }
            else {
            printf("\nO JOGADOR 1 VENCEU!\n");
            }
            printf("\nDeseja jogar novamente? (2=voltar ao menu / 1=sim / 0=nao): ");
                scanf("%d", &jogar_novamente);
                if (jogar_novamente == 0) {
                    opcao = 0;
                    break;
                }
                if (jogar_novamente == 2) break;

            } while (jogar_novamente == 1);
        }
        
      }
    


        

     
  

    return 0;
}
