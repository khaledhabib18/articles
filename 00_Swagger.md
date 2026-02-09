Today while scrolling on LinkedIn I saw a picture of an organised APIs documentation which attracts me then I took this photo passe it to Chat GPT and asked him how this docs ware made then I was introduced to Swagger -> https://swagger.io/

then I wanted to know how to use it to make such docs so Chat GPT introduce me to @nestjs/swagger npm package then I visited its page on npm in order to understand it and make use of it in my future project in order to make collaboration easier with Front-end developers

in this post I will share with you what I have learned today:
fist I visited Nest JS documentation (Which is really very good)
https://docs.nestjs.com/openapi/introduction
here I found step by step guide on how to use it in Nest JS application then I have made an Example project to apply what I learned from it

# Using Steps

## 1- Installation

in order to be able to use it with Nest js we need to install the following packages

```terminal
npm install --save @nestjs/swagger
```

## 2- Adding Configuration in main.ts file

```ts file:main.ts
import { NestFactory } from "@nestjs/core";
import { SwaggerModule, DocumentBuilder } from "@nestjs/swagger";
import { AppModule } from "./app.module";

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  const config = new DocumentBuilder()
    .setTitle("API Documentation Example")
    .setDescription("description")
    .setVersion("1.0")
    .addTag("Admin")
    .build();
  const documentFactory = () => SwaggerModule.createDocument(app, config);
  SwaggerModule.setup("api", app, documentFactory);

  await app.listen(process.env.PORT ?? 3000);
}
bootstrap();
```

here in order to make a document which follows the OpenAPI specifications we use `createDocument()` function from the `SwaggerModule` class which takes two arguments:

- nest js app instance
- Swagger options object which we created using the `Document Builder` class from the package
  also it can takes a third argument which is of type `SwaggerDocumentOptions`.

after we create the document we call the `setup()` function which takes

- path to the mount Swagger UI.
  here we used 'api' that means if we are running the app on the local environment we can access the Swagger UI by hitting the following endpoint `http://localhost:3000/api`
- nest js application instance
- the document object we create above
- also it can take optional configuration parameter

now we can start our app

```terminal
npm run start:dev
```

then we can visit the endpoint we specified `http://localhost:3000/api`

![Swagger Ui](./images/00_1.png)

also you can download a JSON file describing your API documentation by hitting the endpoint
`http://localhost:3000/api-json`
![Swagger JSON File](./images/00_2.png)

# Some Configuration

## 1- Document options

on creating the document we can pass an argument of type `SwaggerDocumentOptions`
you can find the interface of this type here [Nest Docs](https://docs.nestjs.com/openapi/introduction#document-options)
you can visit this in order to know what each property does

## 2- Setup options

here we can configure the UI as we need by passing a fourth argument of type `SwaggerCustomOptions` to the `setup()` function of the `SwaggerModule` class
you can find the interface of this type here [Nest Docs](https://docs.nestjs.com/openapi/introduction#setup-options)

# Types and Parameters

the swagger module search for all`@Body()` `@Query() ` `@Param() `decorators from the nest common package and then add them to the API documentation
also the nest swagger module has a decorator `@ApiProperty()`
let's wee it with a practical example in our project by making

- POST request rout handler in our controller with a DTO class for validation in order to see it in the API docs
  we will ignore the validation part now we only need to see the docs
  - first we will create a file `CreateUserDto.dto.ts`

```ts file:createUserDtp.dto.ts
import { ApiProperty } from "@nestjs/swagger";

export class CreateUserDto {
  @ApiProperty()
  name: string;

  @ApiProperty()
  email: string;

  @ApiProperty()
  password: string;
}
```

- then we will add the route handler in the controller

```ts file:app.controller.ts
import { Body, Controller, Get, Post } from "@nestjs/common";
import { AppService } from "./app.service";
import { CreateUserDto } from "./createUserDto.dto";

@Controller()
export class AppController {
  constructor(private readonly appService: AppService) {}

  @Get()
  getHello(): string {
    return this.appService.getHello();
  }

  @Post()
  signup(@Body() data: CreateUserDto) {
    console.log(data);
  }
}
```

now we can see the docs of this endpoint in our swagger UI as follows
![Post Swagger UI](./images/00_3.png)

from here on you can continue your journey with the docs in order to know more and more about this great package provided by Nest Js framework in order to know how to use Swagger OpenAPI specification within the NestJS app
