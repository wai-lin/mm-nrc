# Myanmar National Registration Card JSON Data and Utils Helpers

### Installation

```sh
npm install mm-nrc
# OR
yarn add mm-nrc
```

### Documentation

- [Website](https://wai-lin.gitbook.io/mm-nrc/)

#### ! Important

States has `NAY PYI TAW` as `9*` which is not needed in NRC. You may use it as you needed.

```json
{
  "id": "sH0ybsmxNuxmeOT_",
  "code": "NAYPYITAW",
  "number": { "en": "9*", "mm": "၉*" },
  "name": { "en": "NAYPYITAW", "mm": "နေပြည်တော်" }
}
```

When using the library as NRC input, you also need to include NayPyiTaw townships as Mandalay townships.

#### Duplicate township `short` names

Township `short` names (e.g. `KAKANA`) are **not unique**. The same `short` is shared by townships in different states, and sometimes by several townships in the same state. If you render townships in a `<select>` (e.g. an NRC input), you will see duplicate options unless you opt out of them.

- **Across states**: harmless when you list townships per state (`getNrcTownshipsByStateId`), since the NRC state number + short name stays unambiguous.
- **Within one state**: these need handling. Currently affected (`stateCode` - `short`: townships):
  - `7` - `AHPHANA`: OKPO, OKPHAT
  - `7` - `KAKANA`: KYAUKKYI, KUAUKKONE
  - `11` - `BATHATA`: BUTHIDAUNG, MAUNG TAW
  - `12` - `OUKAMA`: NORTH OKKALAPA, SHWE PAUK KAN
  - `13` - `MAKHANA`, `MAMANA`, `MASATA`, `MAYANA`, `PALATA` (and `-`, which is a placeholder, not a real short name)

Example of two townships sharing `short` (`KAKANA`):

```json
[
  {
    "id": "kNzKQzngDxzc_g4n",
    "code": "KONGYAN",
    "short": { "en": "KAKANA", "mm": "ကကန" },
    "name": { "en": "KON GYAN", "mm": "ကွမ်းယန်" },
    "stateId": "DZ1kOrvrt-7LntG4",
    "stateCode": "13"
  },
  {
    "id": "TlduR30XkXtXbhfo",
    "code": "KYAUKKYI",
    "short": { "en": "KAKANA", "mm": "ကကန" },
    "name": { "en": "KYAUK KYI", "mm": "ကျောက်ကြီး" },
    "stateId": "zBMPM_jGuwbus35I",
    "stateCode": "7"
  }
]
```

##### How to opt out of duplicates

Keep only the first township for each `short.en` within a state:

```ts
import { getNrcTownshipsByStateId } from "mm-nrc";

function getUniqueTownships(stateId: string) {
  const seen = new Set<string>();
  return getNrcTownshipsByStateId(stateId).filter(({ short }) => {
    if (seen.has(short.en)) return false;
    seen.add(short.en);
    return true;
  });
}
```

Or, to keep every township but make options distinguishable, use `id` as the option key/value and show the township name next to the short name, e.g. `KAKANA - KYAUK KYI`.

Note that deduplicating hides some townships from the list; if you must support every township, prefer the second approach.

##### Functions

```ts
/** get all nrc raw data */
function getNrcData(): {
  nrcStates: NrcState[];
  nrcTownships: NrcTownship[];
  nrcTypes: NrcType[];
};

/** get all nrc raw states */
function getNrcStates(): NrcState[];

/** get all nrc raw townships */
function getNrcTownships(): NrcTownship[];

/** get all nrc raw types */
function getNrcTypes(): NrcType[];

/** find single nrc state by it's id */
function getNrcStateById(id: string): NrcState;

/** find single nrc township by it's id */
function getNrcTownshipById(id: string): NrcTownship;

/** find single nrc type by it's id */
function getNrcTypeById(id: string): NrcType;

/** find all nrc townships with state id */
function getNrcTownshipsByStateId(stateId: string): NrcTownship[];
```

##### Types

```ts
type NrcState = {
  id: string;
  code: string;
  number: {
    en: string;
    mm: string;
  };
  name: {
    en: string;
    mm: string;
  };
};

type NrcTownship = {
  id: string;
  code: string;
  short: {
    en: string;
    mm: string;
  };
  name: {
    en: string;
    mm: string;
  };
  stateId: string;
  stateCode: string;
};

type NrcType = {
  id: string;
  name: {
    en: string;
    mm: string;
  };
};
```

#### Helpers

````ts
/**
 * convert english nrc to myanmar nrc
 *
 * ```js
 * const mmNrc = convertToMmNrc('12/TAMANA(N)112233')
 * console.log(mmNrc) // ၁၂/တမန(နိုင်)112233
 * ```
 */
function convertToMmNrc(engNrc: string): string;

/**
 * convert myanmar nrc to english nrc
 *
 * ```js
 * const mmNrc = convertToEnNrc('၁၂/တမန(နိုင်)112233')
 * console.log(mmNrc) // 12/TAMANA(N)112233
 * ```
 */
function convertToEnNrc(mmNrc: string): string;

/** regex to check if the Nrc is correct pattern */
const pattern = {
  en: /\d{1,2}\/[A-Z]{6,6}\((N|E|P|T|R|S)\)\d{5,6}/,
  mm: /[၀-၉]{1,2}\/[က-အ]{3,3}\((နိုင်|ဧည့်|ပြု|သာသနာ|ယာယီ|စ)\)([၀-၉]{5,6}|[0-9]{5,6})/,
};

/**
 * destructure the provided nrc string
 *
 * ```js
 * const { nrcNumber, nrcType, stateNo, townshipCode } = splitNrc('12/TAMANA(N)112233')
 * console.log({
 *  nrcNumber, // 112233
 *  nrcType, // N
 *  stateNo, // 12
 *  townshipCode, // TAMANA
 * })
 * ```
 */
function splitNrc(nrc: string): {
  stateNo: string;
  townshipCode: string;
  nrcType: string;
  nrcNumber: string;
};
````
