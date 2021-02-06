# Cow List

Returns a list of all the cows in the datastream document. 

Called using a function similar to bellow.

_Filtering to come_

### Usage
```js
import { cowList, openDatastream } from 'nmr-datastream';

(async () => {
  datastream = await openDatastream('./path/to/your/datastream');

  console.log(cowList(datastream));
})();
```

### Result
An array containing an object with following keys (and output type) listed below.
```
    producerNumber: number;
    herdCode: number;
    lineNumber: number;
    DSIdentifier: string;
    breedCode: string;
    otherBreedCode: string;
    identityNumber: string;
    IDType: string | undefined;
    alternateIDNumber: string;
    pedigreeStatus: string | undefined;
    pedigreeClassChangeDate: Date | null;
    genuineIdentity: boolean;
    shortName: string;
    longName: string;
    isYoungstock: boolean;
    dateOfBirth: Date;
    dateEnteredHerd: Date | null;
    dateLeftHerd: Date | null;
    inHerd: boolean;
    leftHerd: string | {
      date: Date;
      reason: string | undefined;
    };
    sireInformation: {
      breed: string;
      identity: string;
      IDType: string | undefined;
    };
    damInformation: {
      breed: string;
      identity: string;
      IDType: string | undefined;
      pedigreeStatus: string | undefined;
      genuineIdentity: boolean;
    };
    PTA: {
      evaluationGroup: string | undefined;
      evaluationSource: string | undefined;
      evaluationDate: Date | null;
      reliability: number;
      milkKG: number;
      fatKG: number;
      proteinKG: number;
      fatPercentage: number;
      proteinPercentage: number;
    }
```