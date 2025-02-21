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

## Testes unitários e de integração
estão na pasta `test/` e as funçãozinhas utilitárias deles na pasta `testing/`.  

Para rodar os testes
```
flutter test
```

# Arquitetura
Seguindo a recomendação da google [tutorial ](https://docs.flutter.dev/app-architecture)
