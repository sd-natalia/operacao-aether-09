```text
              .       *             .           *      .
         *         .      ________________         .
   .                  ___/    AETHER-09   \___           *
         ___________/    |  [==========]  |    \___________
        |  |  |  |  |    |  |  SIGNAL  |  |    |  |  |  |  |
        |__|__|__|__|====|  |  LOCKED  |  |====|__|__|__|__|
        |  |  |  |  |    |  [==========]  |    |  |  |  |  |
        |__|__|__|__|    \________________/    |__|__|__|__|
      .                      \   ||   /                  .
             *                \__||__/         .
                                 ||    )))
          .                     /  \  )))    *
                               /____\
                 --- TELEMETRIA INTERCEPTADA ---
```

# Operação AETHER-09 — Retomada de Controle Orbital

> **ALERTA DA ESTAÇÃO TERRESTRE — PRIORIDADE CRÍTICA**  
> O satélite de monitoramento **AETHER-09** teve seu canal de comando sequestrado por um grupo atacante. Antes que o sistema entrasse em bloqueio total, nossas antenas conseguiram interceptar **9 pacotes de telemetria ofuscados** na banda de emergência.

Cada pacote esconde uma palavra-chave do protocolo de retomada de comando (*override*). Sua equipe precisa decodificar e integrar os **9 pacotes válidos** na branch `main` antes que o satélite saia da janela de contato. Quando o 9º canal for restaurado, o Controle de Voo automatizado enviará o sinal de retomada e liberará a **Flag Final**.

---

## Protocolo da Estação Terrestre (Passo a Passo)

1. Acesse a aba **Issues** e escolha um pacote de telemetria ainda **aberto** (de `#1` a `#9`). Deixe um comentário avisando que você assumiu aquele canal para evitar trabalho duplicado.

2. Clone o repositório (apenas uma vez) e entre na pasta:
   ```bash
   git clone <url-deste-repositorio>
   cd <nome-da-pasta>
   ```

3. Sincronize sua máquina com a branch principal:
   ```bash
   git switch main
   git pull
   ```

4. Crie uma branch isolada para o seu patch (troque `XX` pelo número de 2 dígitos do seu pacote, ex.: `04`):
   ```bash
   git switch -c patch/pacote-XX
   ```

5. Decodifique o sinal da sua Issue e salve **apenas a palavra resultante** (em MAIÚSCULAS) no arquivo `telemetria/pacote-XX.txt`.

6. Rode `git status` para conferir o estado dos arquivos — altere **apenas** o seu arquivo dentro de `telemetria/` para não contaminar o envio.

7. Registre o commit e faça o uplink da sua branch (troque `N` pelo número real da Issue, **sem zero à esquerda**, ex.: `#4`):
   ```bash
   git add telemetria/pacote-XX.txt
   git commit -m "restaura pacote de telemetria XX (closes #N)"
   git push -u origin patch/pacote-XX
   ```

8. Abra uma **Pull Request (PR)** apontando para a branch `main` e inclua `closes #N` (ex.: `closes #4`) na descrição da PR.

9. Aguarde alguns segundos pela resposta do **Controle de Voo Automático**:
   - Se houver algum erro, leia o relatório no comentário da PR, corrija na mesma branch e faça um novo `git push` (ou edite a descrição da PR).
   - Se o sinal estiver íntegro, o sistema aprovará e fará o **merge automático** na `main`.

10. Após o merge (e ao fim da operação), atualize sua `main` local:
    ```bash
    git switch main
    git pull
    ```

---

## Regras de Segurança Operacional (OPSEC)

* **Nunca** tente enviar alterações direto para a branch `main`. Todo patch deve passar por uma Pull Request.
* **Nunca** envie arquivos extras, temporários ou credenciais. Na dúvida, rode `git status`.
* **Lembre-se:** o fechamento automático da Issue exige o número sem zero à esquerda (use `closes #1`, e não `closes #01`).
