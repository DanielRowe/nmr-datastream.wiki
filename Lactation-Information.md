A lactation overview relevant to each cow, including 305 day qualifying lactations, natural lactations and other relevant information including calvings, total services and relevant health information. There is a separate lactation overview per lactation for each cow.

### Usage
```js
import { lactationList, openDatastream } from 'nmr-datastream';

(async () => {
  try {
    const datastream = await openDatastream('./path/to/your/datastream');

    console.log(lactationList(datastream));
  } catch (e) {
    console.log(e);
  }
})();
```

### Returns

For IDType see: /src/lookups/IDType.ts

SireID, SireBreed etc refer to the calf not cow.

Most identifiers should be self explanatory

Returns an array with the following objects.  **One cow may have multiple records.**

```js
{
  DSIdentifier: string,  // Used to cross reference between cows within the datastream file - see DSIdentifier wiki page for more.
  lineNumber: number,
  lactationNumber: number,
  estimatedLactationNumber: number,
  breed: string,
  totalCalves: number,
  totalMaleCalves: number,
  totalFemaleCalves: number,
  totalDeadCalves: number,
  numberDaysDry: number,
  totalServices: number,
  missedRecordings: number,
  healthCounts: {
    lameness: number,
    sickness: number,
    mastitis: number,
  },
  seasonalAdjustment: number,
  financialValue: number,
  productionIndex: number,
  productionBase: number,
  calvingInterval: number,
  ageAtCalving: number, // In months
  calvingDate: Date,
  authenticCalvingDate: boolean,
  sireBreed: string,
  sireID: string,
  sireIDType: string,
  sireAuthenticID: boolean,
  calves: [{ // Array with following objects
    breed:string,
    id: string,
    idType: string | undefined,
    authenticID: boolean,
    sex: string // F, M or D (dead)
  }],
  qualifyingLactation: {
    qualifyingLactation: boolean,
    authenticTotals: boolean,
    milkYield: number,
    fatKG: number,
    proteinKG: number,
    lactoseKG: number,
    totalDays: number,
    total3xMilkedDays: number,
    milked3XStartDays: number,
    lactationEndDate: Date | undefined,
    endReason: string | undefined,
    totalRecordings: number,
    averageCellCount: number,
    cellCountsOver200: number,
  },
  naturalLactation: // Same as qualifying lactation - this object doesn't always exist.
}
```