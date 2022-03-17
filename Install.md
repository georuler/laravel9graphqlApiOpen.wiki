# laravel install

**laravel install**

```bash
composer create-project laravel/laravel laravel9graphqlApiOpen
```
**lighthouse install** &nbsp;
<br>
*라라벨에서 graphql api 서버를 구동할 수 있는 패키지*
```bash
composer require nuwave/lighthouse 
```

*lighthouse schema add*
```bash
php artisan vendor:publish --tag=lighthouse-schema
```

**lighthouse config copy**
```bash
cp vendor/nuwave/lighthouse/src/lighthouse.php config/
```

**lighthouse:ide-helper install**
```bash
php artisan lighthouse:ide-helper
```

**graphql-playground install**
<br>
*graphql 쿼리를 테스트 할 수 있는 플러그인 & api document*
```bash
composer require mll-lab/laravel-graphql-playground
```

**playground-config add**
```bash
php artisan vendor:publish --tag=graphql-playground-config
```


<h2>순서대로 설치 후 php artisan serve 로컬서버 구동</h2>

[playground 접속](http://127.0.0.1:8000/graphql-playground)



