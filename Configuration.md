There is a Service called `StarRatingConfigService` which you can use to configure all star rating conponents.

You can do so by overriding the `StarRatingConfigService` in your modules providers section.

## Implement a custom config service

Create a new service by using the cli `ng generate service pathToFolder/serviceName --module=pathToModule/moduleName.ts`
Extend `StarRatingConfigService` and override some properties:

```typescript
@Injectable()
export class CustomConfigService extends StarRatingConfigService {

  constructor() {
    super();
    this.numOfStars = 3;
    this.staticColor = 'positive';
  }
}
```

In your module implement the needed providers:

```typescript 
 providers: [
    {
      provide: StarRatingConfigService, useClass: CustomConfigService
    }
  ]
```