Events relevant to each cow, including milk recording results, services, latest calving, lactation overview and other relevant health events.

### Params
You can pass an optional parameter for an `afterDate` to filter out events prior to your desired capture date.

`afterDate` must be Date object.

### Usage
```js
import { statementInformation, openDatastream } from 'nmr-datastream';

(async () => {
  try {
    const datastream = await openDatastream('./path/to/your/datastream');

    console.log(statementInformation(datastream));
  } catch (e) {
    console.error(e);
  }
})();
```

### Returns
Returns an array with the following objects - Each cow should only have one of these, with all information relevant to their current lactation contained.

```js
{
  DSIdentifier: string,  // See DSIdentifier page on wiki for further information.
  liveFlag: string,
  lineNumber: number,
  isYoungstock: boolean,
  breedCode:string,
  lactationNumber: number,
  lactationIsEstimate: boolean,
  complete305: string,
  managementGroup: string,
  previousCalvingDate: Date,
  calfSireInformation: {
    sireBreedCode: string,
    sireIdentity: string,
    sireIdentityType: string | undefined,
    sireAuthenticIdentity: boolean,
  },
  daysDryBetweenLactations: number,
  milkSamples: [{
    date: Date,
    timesMilked: number,
    milkYield: number,
    butterfatPercentage: number,
    proteinPercentage: number,
    lactosePercentage: number,
    scc: number,
    estimatedRemark: string | boolean | undefined,
    noSample: string | boolean | undefined,
  }],
  services: [{
    date: Date,
    authenticService: boolean,
    sireBreed: string,
    sireIdentity: string,
    sireIDType: string | undefined,
    authenticSire: boolean,
    pdStatus: string | undefined,
  }],
  calvings: [{
    date: Date,
    authentic: boolean,
    assumed: boolean,
    calves: [{
      breed: string,
      id: string,
      idType: string | undefined,
      authenticID: boolean,
      sex: string,
    }]
  }],
  /* otherEvents are any of the following type of events: 
      No sample, Assumed 1x Milking, 1x A Day Milking, Assumed Dry, Dry
      Sucking, Absent, Barren, Abortion, Sick, Lameness, Mastitis, Dead
      Sold In Previous Herd, Sold
  */
  otherEvents: [{
    date: Date,
    eventType: string | undefined,
    authenticEvent: boolean,
  }],
  currentLactation: {
    lactationDays: number,
    totalMilkKG: number,
    totalFatKG: number,
    totalProteinKG: number,
    totalLactoseKG: number,
    totalFatPercentage: number,
    totalProteinPercentage: number,
    totalLactosePercentage: number,
    totalValue: number,
    averagePPL: number,
    seasonalityApplied: boolean | undefined,
    averageSCC: number,
  }
}