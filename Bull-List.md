# Bull List

### Usage
```js
import { bullList, openDatastream } from 'nmr-datastream';

(async () => {
  datastream = await openDatastream('./path/to/your/datastream');

  console.log(bullList(datastream));
})();
```

### Returns

bullList Function returns the following array of objects:

```ts
  shortName: string,
  longName: string,
  breed: string,
  herdbookNumber: string,
  ptas: [{ // Array containing following objects... 
    evaluationGroup: string | undefined,
    evaluationSource: string | undefined,
    evaluationDate: Date | null,
    reliability: number,
    milkKG: number,
    fatKG: number,
    proteinKG: number,
    fatPercentage: number,
    proteinPercentage: number,
  }],
```