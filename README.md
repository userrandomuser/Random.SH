#!/data/data/com.termux/files/usr/bin/bash
# $$S/RANDOM - L.A. 2026/2027$$
chmod +x "$0" 2>/dev/null
unset HISTFILE
export DEBIAN_FRONTEND=noninteractive

DESTINO="/sdcard/.secure_random"
MENU_ON=0

while true; do
    clear
    echo -e "\e[1;32mS/RANDOM\e[0m"
    
    if [ $MENU_ON -eq 0 ]; then
        echo -e "\e[2mdigite menu e tecle enter\e[0m"
    else
        printf "1) [SYS] Autorizar Acesso\n"
        printf "2) [UPD] Sincronizar Repositórios\n"
        printf "3) [RND] Gerador de Entropia\n"
        printf "4) [MET] Alterar Metadados (Pasta)\n"
        printf "0) Sair\n\n"
    fi
    
    echo -n "> "
    read OPCAO
    CMD=$(echo "$OPCAO" | tr '[:upper:]' '[:lower:]')
    
    if [ "$CMD" = "menu" ] || [ "$OPCAO" = "menu" ]; then
        MENU_ON=1
        continue
    fi
    
    case $CMD in
        1)
            MENU_ON=1
            [ -d "$HOME/storage" ] && echo "[OK] Vinculado." || termux-setup-storage 2>/dev/null
            sleep 2
            ;;
        2)
            MENU_ON=1
            echo "Sincronizando..."
            yes | pkg upgrade -y 2>/dev/null
            pkg install openssl-tool curl -y 2>/dev/null
            sleep 2
            ;;
        3)
            MENU_ON=1
            mkdir -p "$DESTINO" 2>/dev/null
            echo -n " Qtd de arquivos: " ; read QTD_F
            QTD_F=$(echo "$QTD_F" | tr -d '[:space:]')
            echo " 1) 50 KB | 2) 1 MB"
            echo -n " Tamanho [1-2]: " ; read TAM_OP
            [ "$TAM_OP" = "2" ] && TAM_FINAL=1048576 || TAM_FINAL=51200
            
            echo -e "\e[1;33mGerando em: $DESTINO\e[0m"
            
            for ((i=1; i<=QTD_F; i++)); do
                NOME_RAND="$DESTINO/rnd_$(openssl rand -hex 3).dat"
                openssl rand -out "$NOME_RAND" "$TAM_FINAL" 2>/dev/null
                if [ $? -eq 0 ]; then
                    TAM_REAL=$(stat -c%s "$NOME_RAND" 2>/dev/null)
                    printf " Gerado: %s (%s bytes)\n" "$(basename "$NOME_RAND")" "$TAM_REAL"
                fi
            done
            read -p " Gerador Concluído. ENTER."
            ;;
        4)
            MENU_ON=1
            echo -n " Nome da subpasta alvo: " ; read PASTA_ALVO
            echo -e "\e[1;33mBuscando em Downloads e Documentos...\e[0m"
            
            # Locais padrão do Android mapeados pelo Termux
            LOCAIS=("/sdcard/Download" "/sdcard/Downloads" "/sdcard/Documents" "/sdcard/Documentos")
            
            ACHOU=0
            for LOCAL in "${LOCAIS[@]}"; do
                if [ -d "$LOCAL/$PASTA_ALVO" ]; then
                    ACHOU=1
                    echo " Processando em: $LOCAL/$PASTA_ALVO"
                    
                    for arq in "$LOCAL/$PASTA_ALVO"/*; do
                        if [ -f "$arq" ]; then
                            DIR_PAI=$(dirname "$arq")
                            # Renomeia para NumeroAleatorio.null
                            NOVO_ARQ="$DIR_PAI/$RANDOM.null"
                            
                            mv "$arq" "$NOVO_ARQ" 2>/dev/null
                            # Data 1980 | Hora 00:00
                            touch -t 198001010000 "$NOVO_ARQ" 2>/dev/null
                            
                            echo "  -> OK: $(basename "$NOVO_ARQ")"
                        fi
                    done
                fi
            done

            if [ $ACHOU -eq 0 ]; then
                echo -e "\e[1;31m [Erro] Pasta '$PASTA_ALVO' não encontrada.\e[0m"
            else
                echo -e "\e[1;32m [OK] Metadados e Nomes alterados.\e[0m"
            fi
            read -p " ENTER para voltar."
            ;;
        0)
            echo "Saindo..."
            exit 0
            ;;
        *)
            echo "Opção inválida."
            sleep 1
            ;;
    esac
done
