# frontend-test

Para rodar este projeto use:

## Crie a imagem:

```Docker
docker build -t frontend-test-img .
```

## Crie o container:

```Docker
docker run -it --name frontend-test-dev-container -v $(pwd):/app -w /app frontend-test-img bash
```

## Uma vez criado, use:

```Docker
docker start -ai frontend-test-dev-container
```
