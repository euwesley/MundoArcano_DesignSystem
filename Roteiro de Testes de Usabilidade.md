# **Mundo Arcano — Plano de Testes de Usabilidade do MVP**

Este guia descreve o protocolo oficial para conduzir testes de usabilidade com usuários reais (Mestres de Jogo), validando a eficiência, a carga cognitiva e a eficácia das mecânicas do **Mundo Arcano**.

## **1\. OBJETIVOS DO TESTE**

1. **Validar a Projeção de Segunda Tela (TV/Mesa):** Confirmar se o GM consegue abrir, enquadrar, alinhar a grade e rodar o mapa de combate no monitor externo de forma natural e sem interromper a narrativa física.  
2. **Avaliar o Botão Mágico "Gerar Mapa Contextual":** Testar se a IA preenche corretamente as configurações do cartógrafo a partir do contexto do combate e se o mestre compreende este atalho.  
3. **Medir a Latência Percebida:** Avaliar se as micro-animações e mensagens de carregamento temáticas mitigam de forma eficaz a espera pelas chamadas de API do Gemini e do Milvus.

## **2\. PERFIL DOS USUÁRIOS DE TESTE (Recrutamento)**

* **Quantidade:** ![][image1] Mestres de Jogo ativos (número ideal segundo a metodologia de Jakob Nielsen para detectar 85% dos problemas de usabilidade).  
* **Experiência:** Mestres com hábito de narrar presencialmente utilizando algum tipo de suporte digital (notebooks, tablets ou monitores na mesa) ou usuários assíduos de VTTs online (Roll20, Foundry VTT).

## **3\. ROTEIRO E TAREFAS DOS TESTES**

O moderador do teste deve guiar o GM através de uma simulação de jogo real usando os seguintes cenários:

### **Tarefa 1: Ativação de Regras específicas na Biblioteca**

* *Cenário:* "Acabou de carregar o manual de regras. O seu grupo de jogo está prestes a entrar em combate. Ative o livro na biblioteca, mas certifique-se de desativar o capítulo sobre magias para manter o foco apenas nas regras de combate físico."  
* *O que observar:* O usuário compreende o componente visual de "Foco da IA"? Demora muito tempo para configurar?

### **Tarefa 2: O Combate e o "Magic Click" do Cartógrafo**

* *Cenário:* "Os seus jogadores foram emboscados por Goblins numa floresta densa e com muita névoa. No seu editor de campanha, localize a cena de combate e gere o mapa tático para esta batalha com o mínimo de cliques possível."  
* *O que observar:* O GM clica no botão "Gerar Mapa Tático Deste Combate"? Ele compreende que o preenchimento de parâmetros do cartógrafo no painel direito foi automático?

### **Tarefa 3: Projeção Física e Ajuste de Grade na Mesa**

* *Cenário:* "O mapa foi gerado. Agora, projete-o na TV deitada na sua mesa de jogo presencial, mude o enquadramento para preencher toda a tela, ative a grade de escala para as miniaturas físicas e rode o mapa 90 graus para alinhar a perspectiva para os jogadores sentados de lado."  
* *O que observar:* Fricção no arrastamento da janela borderless para a TV secundária. Facilidade de uso dos botões de escala, ativação da grade e rotação do mapa.

## **4\. MÉTRICAS DE SUCESSO A MEDIR**

* **Task Completion Rate (Taxa de Conclusão de Tarefas):** Porcentagem de usuários que concluíram as tarefas sem assistência crítica. (Alvo: ![][image2]).  
* **Time on Task (Tempo por Tarefa):** Tempo decorrido para configurar e projetar o mapa de batalha. (Alvo: ![][image3] minutos).  
* **System Usability Scale (SUS):** Questionário padronizado aplicado após o teste. (Alvo: Pontuação superior a ![][image4], indicando usabilidade Excelente).

[image1]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADgAAAAaCAYAAADi4p8jAAACc0lEQVR4Xu2WO2hUQRSG75K10Pgg4LpkX7MvWAQhhkUhYmMQEdKID0RMIxaKCIIWks7WRsFspYJYBTSkDjbamUKsRCsLxU7UxkItXL/jnUlmT3b1guRGcT742b3nnHmeOXduFAUCgb8GY8wB9B51RZVKZbFUKm10/mazubVarT5yfquFfD4/7Pez1jCvE4y7L5fLbeYx02g0dmCbZm67dWw/MjS+jb6hr2hCB2A7iub9xadIloU8UJsseliv17fp4FWwEyN0cJ/fS7ZhB3PGj8F2GZ32bWnC2HfRC+b4lt95NIV5SMf1pVarjdHwJo1G0Sv0DtW8kCzPdyTOs6UK488yx7a2J0IyQwbPyX9+r9ksXnT+QqGw3WZ4ZKVVuvzpAm+4xuVyeRfPn9CSO9/49ssAva3ShfE79pQ9tyfsKRrXcatw9SdZsiY5jnPoO/bDYpDsSpa9ZgPhJdQk9pnUSlLR/yndj4a4e8TNRLbueJ5mnI+UzV4V2ourv8h7qcjCZIGyUHlrmnWuP6HVam2JvJdKsVgs2UzO8ZhdiVRIZlz9OeRoYl8y8VGdXO/664eJX4hv0Gs2P6/9Drn/Zqm7Pdphj0AXvWSB17X/FwzJJWwnkEj28h4I458xccmcdzbbVhYoGvXjl5GsqPpbRnbFxFdG1ySsP0G+cIifou/jSUX8Tt2PDzFXZR7+Ar0j+mTgBuGcRAsscJP2CdX4yvjwuwmsNYw/gTrtdnuDszG3k9i+oGN+7E/YkYM4PsuuWMnnmXwZ9CBXBrGLkmntSxkppSvoMTqLbpl44y+ITwf/s3DSymTuCBt/KNE3aCAQCAQC/yE/AML+tKKoBMNsAAAAAElFTkSuQmCC>

[image2]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADsAAAAZCAYAAACPQVaOAAADnUlEQVR4Xu2WTYiNURjH35tRhBiMy8yd+947E7fZDHWTkq8FZRYj+UpGsjayIJQsFGIsJGYaHzPJBs2kCPkswmKKsvFVrEQWYiE2Svz+857DmWOuea+ZRur+6+mc85znOef5n/O8z3mDoIQS/ikymcyEqqqqSXQT/pxFPp8fmUwmx/j6/wmJMAy3pdPpS7SHIH2iP0KpVGo0823V1dXL/LlhQTabzSlA5CTBrv9DkOtkI1v5uPP45dE/o60JIuJ7kbdIM7Yht51ibjXjx7Tt2JS5/sMCNl/JLXTR1pmAttB/qACtTU1NzXh0t0SgoqJiLPazREy+zjpbkfu5XG6cxqwzj/F2rYv9WtomdGuQi9rH+hUETqMkvv5vAaEkm1/3NtettLLPHqvAZqcOgLbc6hQ88lxraIz9GcZ3dRjGRzd9zNqDBDYtsdNXKaITlpMpAoOCCegFKTrd04tch+mXi6jIuDYEPRv9Zxs8/V0uWTO/z9qzzhLkSFBk+iY4zXoWuoZ0IlnfIC7M4b1DXkFmoXRKWfo3HRJ1yAefrDmoL8h+jZlfRP+lzRL6m+watbW1U5jvipW+hWAKS7fELxgxkSDoHfh/l9A/nY6q6TbNycCSKkTW6vWcoGs38TTTP29uuUw3Gjt9BwKLZ5FONr6HzAlMoDExQrdjCSPvlXLBL7KN0g9E1kBZN1P+qt5SiKSTvvpu5+B3mHapxo5vcWCRaUhbEaRVjDYrbWnnmlsV4W/0N8iAfkMRZPtAaYvNBSe1VyK3VSNodyMrfJ+ioMJl0ukBgWT8eRe6AeyeVFZWVhuVbllvqb7F3kpbiFQhvYM+6Wuerx6kSWOz9nFb0IpCGN1qK3In5q3KpwM56uuVYug/ilDaFDGflCWL7HL1Fl76itxMbD+hazQmqhcHFfcvrwEQRt/rKeQKC9YHMUhaiEBoqqkLk36PkDqdPO1d5GrGeeMJdDG6r2pdX8FPX8EejkNWuoNZ5+elEFQIBv386PTxfeqlu4rIRvRnA3MrBLUeee3sY38He5SePz0j9KZvOipyP2EO4I0lq0Ok384nNNm1c2Gr2Z0wStn4KdA/RqSjp+dDGBUM/RV1o7vBPlOtkfOs6BNZbojqkGa5iwk6QPQtwe8ZVoZPh53Dbn4Y/XT4dhGYbGDTA0Px9+TCFLVGZBU3NSPoP4CE5mRDVi3QAfgGWkeECsVHFZ7I/DkdJu3lQf1klFBCCSWUUMLQ4QeVCQiJHmf1hQAAAABJRU5ErkJggg==>

[image3]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADAAAAAZCAYAAAB3oa15AAACJklEQVR4Xu2VPUhbURTH3yMKFj8QSgjN1/OF0CylS9CuKjg4iEtRJx0K4uZmFQQLnfqBUNCxVB38QBwcShEECy6WgpOTILjo1nZSBBH7OyZPX08jyX1J6fJ+8Cd59/7Pveck595nWSEhIf+aSDqdHmgDPVEKbA34h1Op1BP5zlAkkUgkGRutdI2qSSaTD9iwj/0+OI5zgs54zmtfKYhpxfuNmGul9/l8vl77jYnFYo3lFpIC2LCXZDpJZsakgGg02oT/MzpAR8QtsM4zpmztNcJ13RwLrqPlbDYb1fP3QQIvTQsg4UViHum5INhSPYvtoLl4PJ7ShnL8rwIiLNCNdtE7DtFDbaiUgAWsETNbbKMTYjcrPcARfP0E7aFpWqVFG0wJUgDeLfIYtAp9bxP/mrFD2tjR/hvkUBIwhHEf47gcVO0JimkBYOdyuWb59Aa4UttZ45wcX93ZfDDZhY4xjMkNouerIUABfyGxsgbavvfHVf/CRC3aRzAtgBze4L/E3+ON+Qr4Ki3m95fCOwffnSoPsFCmANlLkDfuDW2FG+jKX4DXQox9sgzeB39coU7Aa61YwLkkoecYf+EU3rIrPNbJmHQBmrTuEpU8pvD84hB3eLEm2AQ+ZYEv6CNytUEjfUriq3h/FhP0dIpmPR+ePp4vpGWtYsLSyozNow0SH+FzCf1AvbcbBIVFXPSWg57VczXGzmQyjynsOUV0+lssJCQkJKSm/AYaz5TqJTTWrgAAAABJRU5ErkJggg==>

[image4]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAD4AAAAZCAYAAABpaJ3KAAAD1klEQVR4Xu2WbWiOURjH7ycj8v4yy97Os2erZflAkzXNN8nS0NDUVkhMvgixhC8k8UXNRm1r85LmZeUTKco0RSml8EEto5UofKGUbH7X7nMex9l932Pa1NPzr6v7Pv9zXeec/znXefG8NNIYE5SWlk4sKSmZ5PIpj3g8Xo+tdvn/ChmQUupSXl7eIr4LbCsoKMiS1RK//Pz8TXDLMzMzp1GMFRYWzoerI36x0+RvSCQSM/HrkLbcutzc3CnEb8VmuXWCoqKiGcTuod8W7KiMyfUBMeLLqGvEzmFr4Ca4TsNAww04D4bYR2whbhk0fj2g/oYIc9u0gU85fZw0ZcTOoa0auAvUfcbeqABBTBS0eobfDvwn81/J/yv4ZZZbDO4g9oD6gpycnLl8r2AtZsFCgVMbdlOcLWvF+qRRXGKW33O4t3y71B/OLIM+RUyFKWvh68iwpfBXVbDwDN1fl/wbkvIJYu5IpkiZ/1K493b7/CekzcitJWmL4/ns7Ox5Nq9T57LpQED5rHRk+40ESW9iOsKygn4uBgnXg3/Ht8Hm4aqxr2YcMhFufHFx8XTKPdKvpxdtGPQeK/OsWZW9KzMtqWa5jkq4zDpxh13eIEL4SrgBVzjlKuVvsVqd/rfceFlMyt3YE/xn2/FRkBRrlD3oVsA30dAZvk+xfuwRtsT1syBtNcuh6VYYRAgfEhgmXHhLYJjwYe2GgkGuwPluUGpK6jDQQ57e15Tr8P3kHDZJUCenU5u9XVxECB86cKOES4yO/WfhskKdWKNbIZC941mHGSdorvJXvtOztoqB8tOx3uVthAmnvM8ItHlbuJwf/Pe68X8tXN/jcr3UunVBkEZ1473uHa33XysDTNi8izDh45rqsjq60aqAum3UDfDdZThL+LAO9CQ2ewGZYCNCeAXc9zDhWLXnZ6hcq2HCe3SWRkP596Z0lrwTDfSeGrSFW6nerV9zScAdQPxamwtCmHDOhRy4PuVsO7045lFlxpUsC+RqpvzCjQ2ETk25GpJ3pA34cqzJfg0RUwP3Ddtg+0Y9UV1o4f0yiU5VDP449tgctNJ33H89Js8UJqhI4uE3m0B9QH+QMRsuFFlZWVNxvBcm3PMHsh+7j21X/rtYZnq31NmO0iF22uUN9DuhB/uifj19fyhfQDKjRDDcbbhrfCuxduyhO0nKf9S8Ztw78d3C/0sVMK5QyINFp3noM5Q0yqPx9czqqqArT0CnR4K2yygxQRYC26gXJHBs8kaX/S8m/279mEPvr/awSUlZxEd4oqYq5Bw4FvVETUnIAcmK7416oqaRRhrjip88PE0YNMjm1QAAAABJRU5ErkJggg==>