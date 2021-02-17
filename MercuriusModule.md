### Register Mercurius using `MercuriusModule`

```typescript
import { Module } from '@nestjs/common';
import { MercuriusModule } from 'nestjs-mercurius';

@Module({
  imports: [
    MercuriusModule.forRoot({
      autoSchemaFile: true,
    }),
  ],
})
export class AppModule {}
```

