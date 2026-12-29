# Como planejar uma horta comunitária no Obsidian sem contar a mesma muda duas vezes

A equipe recebeu 24 mudas de alface. Na conversa do grupo, uma pessoa disse que separou oito para o canteiro A e outra avisou que plantou essas oito. Quantas ainda estão disponíveis?

Baixe a [edição em português do Obsidian LifeOS](https://github.com/quanru/obsidian-example-lifeos/releases/download/1.21.0/LifeOS_PT.zip), extraia em uma pasta separada e abra `LifeOS Blank Vault` como cofre. Os números abaixo são de um exercício.

## Identifique o lote antes de somar

Crie a nota `2. Áreas/Horta comunitária.md`. Cada linha registra uma mudança de lugar ou de situação.

```markdown
# Horta comunitária
Lote L4, 24 mudas recebidas na sexta-feira.
| Evento | Origem | Destino | Quantidade |
| --- | --- | --- | --- |
| Reserva | Livres | Separadas para A | 8 |
| Plantio | Separadas para A | Plantadas em A | 8 |
| Reserva | Livres | Separadas para B | 5 |
```

As oito mudas passaram pela caixa de reserva antes de chegar à terra. Subtrair as oito duas vezes deixaria apenas três disponíveis. O saldo correto é de onze livres, cinco separadas e oito plantadas.

## Organize o próximo mutirão

Em `1. Projetos/Plantio de sábado.md`, registre a decisão que depende da contagem.

```markdown
# Plantio de sábado
Conferir o lote L4 em [[Horta comunitária]].
- [ ] Contar as cinco mudas reservadas para B
- [ ] Confirmar quantas das onze livres cabem no canteiro C
```

No **Registro diário**, anote o que de fato foi plantado. Se duas mudas reservadas para B voltarem à caixa de livres, registre essa transferência. A conferência final deve dar 13 livres, 3 separadas e 8 plantadas. A soma continua sendo 24.

---

[Obsidian LifeOS](https://github.com/quanru/obsidian-example-lifeos/releases/tag/1.21.0) · [LifeOS Blank Vault](LifeOS%20Blank%20Vault/) · [LifeOS Vault](LifeOS%20Vault/)
