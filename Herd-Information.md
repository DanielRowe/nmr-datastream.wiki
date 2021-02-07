Basic herd information including farm address, herd prefix and number. Mainly information relevant to the milk recording company.

### Usage
```js
import { herdInformation, openDatastream } from 'nmr-datastream';

(async () => {
  try {
    const datastream = await openDatastream('./path/to/your/datastream');

    console.log(herdInformation(datastream));
  } catch (e) {
    console.error(e);
  }
})();
```

### Returns
Returns an object containing the following

Most are self explanatory - some are no longer in use but values are there should they be applicable to your use case.

See pages 7 / 8 on the Datastream Spec PDF should you need to find out more.

```js
{
  address: {
    line1: string,
    line2: string,
    line3: string,
    line4: string,
    line5: string,
    county: string,
    postcode: string,
  }
  herdPrefix: string,
  pedigreeBreed: string,
  startedRecording: Date | null,
  nmrInformation: {
    nmrCounty: string,
    nmrOffice: string,
    scheme: string | undefined,
    weightingSequence: string,
    lastWeightingMonth: number,
    herdMark: string,
    serviceType: string,
    progenyTest: string,
    lifeTimeYieldMember: string,
    cowCardPrinted: string,
    calfCropIndex: string,
    herdWatchMember: string,
    cellCountMember: string,
  }
}
```