# Básico
- fvm (com alias para só escrever flutter no terminal)

# Comandos

Rodar o app
```
fvm flutter run
```

Formatar o código (rodo isso na ci)
```
dart format lib/
```

Buildar android
```
flutter build appbundle
```

Buildar ios
```
flutter build ios
```
# Dependências
Tem elas no site [pub.dev](https://pub.dev/)  

Baixar as dependencias
```
fvm flutter pub get
```

Para instalar (normalmente)
```
flutter pub add <nome_do_safado>
```

# Testes
_Possivelmente eu estou me confundindo aqui os tipos de teste no flutter em saber o que é unitário, integração e e2e_

## Testes unitários e de integração
estão na pasta `test/` e as funçãozinhas utilitárias deles na pasta `testing/`.  

Para rodar os testes
```
flutter test
```

Rodar o teste com cobertura
```
flutter test --coverage
```

## Teste e2e
Basicamente eles estão na pasta `integration_test/`

[video teste de integração](https://www.youtube.com/watch?v=GEvNj7uogYE)  
[video firebase test lab](https://www.youtube.com/watch?v=RBoMdhPQX1s&t=150s)


# Arquitetura
Seguindo a recomendação da google [tutorial ](https://docs.flutter.dev/app-architecture)
