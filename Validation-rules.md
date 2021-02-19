**Mercurius** has the ability to validate each query received using custom user defined validator functions. Those functions should implement the `graphql` `ValidationRule` interface:
```typescript
export type ValidationRule = (context: ValidationContext) => ASTVisitor;
```

Example using graphql-query-complexity
```typescript
import queryComplexity, { fieldExtensionsEstimator, simpleEstimator } from 'graphql-query-complexity';

@Module({
  imports: [
    MercuriusModule.forRoot({
     //...
     validationRules: (source, variables, operationName) => [
       queryComplexity({
         maximumComplexity: 100,
         variables,
         operationName,
         estimators: [fieldExtensionsEstimator(), simpleEstimator({ defaultComplexity: 1 })],
         onComplete: (complexity: number) => {
           console.log('Query Complexity:', complexity);
         },
      }),
     ]
    })
  ]
})
export class AppModule {}
```

Using Validation rules like this is completely fine, but be aware that you cannot use NestJs dependency injection.

To leverage the true power of NestJs framework, Validation rules can be defined as classes:

```typescript
import { ValidationRule, ValidationRuleHost } from 'nestjs-mercurius';

@ValidationRule()
export class ComplexityValidator implements ValidationRuleHost {
  constructor(
    private readonly configService: ConfigService,
  ) {}

  validate(
    params: {
      source: string;
      variables?: Record<string, any>;
      operationName?: string;
    },
    context: ValidationContext,
  ): ASTVisitor {
    return new QueryComplexity(context, {
      maximumComplexity: this.configService.maxComplexity,
      variables: params.variables,
      operationName: params.operationName,
      estimators: [
        fieldExtensionsEstimator(),
        simpleEstimator({ defaultComplexity: 1 }),
      ],
      onComplete(complexity) {
        console.log('Test validator complexity:', complexity);
      },
    });
  }
}
```
The class should then be registered as a provider:
```typescript
@Module({
  import: [
   ConfigModule,
  ],
  providers: [
    ComplexityValidator,
  ],
})
export class ComplexityModule {}
```


NestJs Mercurius will then merge the injected ValidationRule with the "classic" ones


