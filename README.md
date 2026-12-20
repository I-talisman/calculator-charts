# calculator-charts

Helm-чарти застосунку [calculator-api](https://github.com/I-talisman/calculator-api).

- `charts/calculator-api` - чарт, з якого Argo CD розгортає застосунок.
- Версію образу (`image.tag`), чарту і застосунку оновлює CI репозиторію `calculator-api`
  після публікації кожного нового образу. Значення `latest` - лише шаблон.
- Кожну нову версію чарту [chart-releaser](https://github.com/helm/chart-releaser-action)
  публікує як реліз GitHub і додає до індексу Helm-репозиторію в гілці `gh-pages`.

```
helm repo add calculator https://i-talisman.github.io/calculator-charts
helm search repo calculator --versions
```
