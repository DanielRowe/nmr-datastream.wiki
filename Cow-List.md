# Cow List

Returns a list of all the cows in the datastream document. 

Called using a function similar to bellow.

### Params
Use of parameters is fully optional but allows you to filter results as you need.
| Param | Value | Description |
|------|------|---------------|
|isYoungstock| true / false | Allows you to filter out youngstock, true will output just youngstock, and false only cows.
|dateOfBirth | date | Filters any animal born after date specified |
|dateEnteredHerd | date | Filters any animal who entered herd after date specified |
|inHerd | true / false | Allows you to filter animals who remain in the herd (not sold or died) |
|breedCode| string | Filters by breed code - See breed code wiki page for available codes |
|sireIdentity| string | Filter by sireIdentity - a string of the identity used for the bull in the datastream |

### Usage
```js
import { cowList, openDatastream } from 'nmr-datastream';

(async () => {
  try {
    const datastream = await openDatastream('./path/to/your/datastream');

    console.log(cowList(datastream));
  } catch (e) {
    console.error(e);
  }
})();
```

### Result
An array containing an object with following keys (and output type) listed below.
```js
{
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
}
```