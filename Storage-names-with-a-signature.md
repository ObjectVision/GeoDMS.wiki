A decoupled file can carry in its name a short hash of everything that determines its content, so that a changed setting gives a new file name and the model never reads a file that was made with other settings. GeoDMS reads a file named in a [[StorageName]] whenever the file exists: it does not know which settings produced it. [[Strategic decoupling]] therefore leaves the validity of a decoupled file to the modeller. This page describes a pattern that takes that bookkeeping over in the configuration itself.

The pattern has four parts:

- the signature: a text with every value that determines the content of the file;
- the name: a few readable parts and a hash of 8 characters over the signature;
- the signature file: the signature, written beside the file after the file itself is complete;
- the checks: before the file is read or written, the signature file is compared with the current signature, and the length of the path is checked.

Each combination of settings then gets a file of its own. Switching back to earlier settings finds the earlier file and reads it; a hash collision or a signature file edited by hand stops the model with an error instead of giving it the wrong data.

## 1. collect the signature

The signature is a text that names every value the content depends on. Write it as `key=value` pairs separated by semicolons, for instance `roads_date=20260801;max_dist_m=1500;revision=2`, so that the signature file is a readable record of where the file comes from.

Put in:

- the model parameters that the calculation reads;
- the date or vintage of each source file, because a new delivery under the same file name changes the result;
- the contents of classifications that the calculation uses, when a user can edit them;
- the signatures of the decoupled files that this one is calculated from, so that a change upstream gives a new name downstream as well;
- a revision number for the calculation itself, which you raise when you change an expression that alters the content; the settings do not show such a change;
- the number of elements of the domain, as a cheap check that the stored attributes belong to the same domain;
- the values that are also in the readable part of the name, so that every value in the name is also in the signature.

A value that is forgotten lets the model read a file that no longer fits, without any message. A value too many costs one recalculation. When in doubt, include it.

The text of the signature, and not only its values, determines the name. Rewriting how a value is spelled renames every existing file, even when the content stays the same. When a setting disappears from the model, keep its text in the signature as a fixed literal if the existing files should stay valid.

## 2. make a short name

The name holds what a person needs to recognise the file, such as a date, a region or a variant, and the hash of the signature:

```
%LocalDataProjDir%/Distances_20260801_1a2b3c4d.mmd
```

The whole signature does not fit in a file name. Windows allows 259 characters for a full path unless long paths are enabled, and an mmd store adds the names of its own files to that. A signature with a few dozen settings is longer than that by itself.

GeoDMS has no operator that hashes a text. The function below calculates a polynomial hash with integer arithmetic only, as 8 hexadecimal characters: $h = \sum_i c_i \cdot 16807^i \bmod (2^{31}-1)$, where $c_i$ is the code of the character at position $i$: its position in `Alphabet` plus one, and 0 for a character that is not in it. Because the function uses no library hash, it gives the same name in every GeoDMS version and on every machine, which a file name that is reused between runs needs.

```
function StringHash(parameter<string> Text) -> parameter<string> := Hex
{
	parameter<string> Alphabet  := ' !"#$%&()*+,-./0123456789:;<=>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[]^_`abcdefghijklmnopqrstuvwxyz{|}~';
	parameter<uint64> P         := uint64(2147483647);
	parameter<uint64> B1        := uint64(16807);
	parameter<uint64> B2        := B1   * B1   % P;
	parameter<uint64> B4        := B2   * B2   % P;
	parameter<uint64> B8        := B4   * B4   % P;
	parameter<uint64> B16       := B8   * B8   % P;
	parameter<uint64> B32       := B16  * B16  % P;
	parameter<uint64> B64       := B32  * B32  % P;
	parameter<uint64> B128      := B64  * B64  % P;
	parameter<uint64> B256      := B128 * B128 % P;
	parameter<uint64> B512      := B256 * B256 % P;
	parameter<uint64> B1024     := B512 * B512 % P;

	unit<uint32>      Chars                 := range(uint32, 0, strlen(Alphabet));
	attribute<string> Char       (Chars)    := substr(const(Alphabet, Chars), id(Chars), 1);

	unit<uint32>      Positions             := range(uint32, 0, strlen(Text));
	attribute<string> PosChar    (Positions) := substr(const(Text, Positions), id(Positions), 1);
	attribute<uint64> CharCode   (Positions) := uint64(MakeDefined(rlookup(PosChar, Char) + 1, 0));
	attribute<uint32> i          (Positions) := id(Positions);
	attribute<uint64> W          (Positions) :=
		  ((i /    1) % 2 == 1 ? B1    : uint64(1))
		* ((i /    2) % 2 == 1 ? B2    : uint64(1)) % P
		* ((i /    4) % 2 == 1 ? B4    : uint64(1)) % P
		* ((i /    8) % 2 == 1 ? B8    : uint64(1)) % P
		* ((i /   16) % 2 == 1 ? B16   : uint64(1)) % P
		* ((i /   32) % 2 == 1 ? B32   : uint64(1)) % P
		* ((i /   64) % 2 == 1 ? B64   : uint64(1)) % P
		* ((i /  128) % 2 == 1 ? B128  : uint64(1)) % P
		* ((i /  256) % 2 == 1 ? B256  : uint64(1)) % P
		* ((i /  512) % 2 == 1 ? B512  : uint64(1)) % P
		* ((i / 1024) % 2 == 1 ? B1024 : uint64(1)) % P;
	parameter<uint32> HashValue             := uint32(sum(CharCode * W) % P);
	parameter<string> HexDigits             := '0123456789abcdef';
	parameter<string> Hex                   :=
		  substr(HexDigits, (HashValue / 268435456) % 16, 1) + substr(HexDigits, (HashValue / 16777216) % 16, 1)
		+ substr(HexDigits, (HashValue /   1048576) % 16, 1) + substr(HexDigits, (HashValue /    65536) % 16, 1)
		+ substr(HexDigits, (HashValue /      4096) % 16, 1) + substr(HexDigits, (HashValue /      256) % 16, 1)
		+ substr(HexDigits, (HashValue /        16) % 16, 1) + substr(HexDigits,  HashValue             % 16, 1);
}
```

`StringHash('Ab_9-x,=;')` gives `57154c6e`, and the empty text gives `00000000`; a Python implementation of the same formula gives the same values, which is a way to check a port. Two different signatures of n characters get the same hash with a probability of the order of $n / 2^{31}$. That is small, but not zero, and step 4 turns such a collision into an error.

The powers of 16807 go up to $16807^{2047}$, so the hash is correct for texts up to 2047 characters. A longer text gets a hash without any message, with weights that repeat and so with more collisions. The function does not check the length itself, because an [[IntegrityCheck]] inside a function body is not evaluated when the function is called for its result. Put the check on the signature instead, as in the example below, or add the terms `B2048`, `B4096` and so on, one per doubling.

## 3. write the signature beside the file, after the file

The signature goes into a text file beside the decoupled file, `<name>.signature.txt`, through the [[str|Str-StorageManager]] storage type. It is written only after the file itself is complete, so that a signature file proves two things at once: the file was made with these settings, and its write finished.

The order comes from [[ExplicitSuppliers]]. GeoDMS updates the explicit suppliers of an item before the item itself. The item that the model requests, `Make`, has the signature writer as its supplier, and the signature writer has the data writer as its supplier:

```
container          Write             : StorageName = "=StoragePath"
{
	attribute<float32> dist (Places) := Calc;
}
parameter<string>  WriteSignature    := Signature, StorageName = "=SignatureFile", StorageType = "str", ExplicitSuppliers = "Write/dist";
attribute<float32> Make     (Places) := Write/dist, ExplicitSuppliers = "WriteSignature";
```

Name the attributes of the store in `ExplicitSuppliers`, separated by semicolons. An [[MMD]] attribute gets its file only when its write has finished, so a run that stops halfway leaves no signature file and the next run calculates the file again.

## 4. check the signature before reading or writing

Before the file is read or written, the stored signature is compared with the current one:

- no signature file, or no store: the file was never made, its write did not finish, or it was removed; calculate it;
- the same signature and a store: read the file;
- another signature under the same name: a hash collision, or a signature file changed by hand; stop with an error.

```
parameter<bool>    StoreExists       := ExistingFile('', expand(., Path + '/0Dictionary.dms')) != '';
parameter<bool>    SignatureExists   := ExistingFile('', expand(., SignatureFile)) != '';
parameter<string>  StoredSignature   : StorageName = "=SignatureFile", StorageType = "str", StorageReadOnly = "true";
parameter<bool>    SignatureMatches  := = SignatureExists ? 'StoredSignature == Signature' : 'false';
parameter<string>  Gate              := !SignatureExists || SignatureMatches ? 'ok' : 'other signature'
,	IntegrityCheck = "!SignatureExists || SignatureMatches";
```

`SignatureMatches` is an [[indirect expression|Indirect-expression]], so `StoredSignature` is read only when its file exists. `StoreExists` looks for the dictionary of the mmd store, so that a store removed by hand is calculated again even when its signature file is still there. The [[IntegrityCheck]] is on `Gate`, a separate item that the storage names of the reader and the writer depend on (step 6), so that a mismatch stops both before they touch the file. An mmd store refuses an IntegrityCheck on the container that reads it, `Read` in step 6.

## 5. check the length of the path

Without a check, a path that is too long shows up only when the file is written or read. A check makes it an error before anything is calculated:

```
parameter<uint32>  PathLength        := strlen(expand(., Path)) + strlen('/0Dictionary.dms');
parameter<string>  PathGate          := PathLength <= ModelParameters/MaxPathLength ? 'ok' : 'too long'
,	IntegrityCheck = "PathLength <= ModelParameters/MaxPathLength";
```

`ModelParameters/MaxPathLength` is 259, the limit of Windows without long paths. The added length is that of the longest file name inside the store.

## 6. read the file, or calculate and write it

Both checks come together in the path that the reader and the writer use. The reader declares only the storage; the dictionary of the mmd supplies the attributes, as described on the [[MMD]] page. An indirect expression picks the reader or the writer:

```
parameter<string>  StoragePath       := Gate == 'ok' && PathGate == 'ok' ? Path : '';
parameter<bool>    IsValid           := StoragePath != '' && SignatureMatches && StoreExists;

container          Read              : StorageName = "=StoragePath", StorageReadOnly = "true";
attribute<float32> Distance (Places) := = IsValid ? 'Read/dist' : 'Make';
```

`IsValid` depends on `StoragePath`, so GeoDMS evaluates both checks while it resolves `Distance`. A wrong signature or a path that is too long then fails with the message of its check, at the start of the run. The rest of the model uses `Distance` and does not need to know whether it was read or calculated.

## the complete example

`Places`, `ModelParameters/MaxDist` and `ModelParameters/MaxPathLength` are defined elsewhere in the configuration, and `StringHash` is the function of step 2.

```
container Distances
{
	attribute<float32> Calc (Places) := float32(id(Places)) * ModelParameters/MaxDist;

	parameter<string>  Signature         := 'max_dist_m=' + string(ModelParameters/MaxDist) + ';places=' + string(#Places) + ';revision=1'
	,	IntegrityCheck = "strlen(Signature) < 2048";
	parameter<string>  Path              := '%LocalDataProjDir%/Distances_' + StringHash(Signature) + '.mmd';
	parameter<string>  SignatureFile     := Path + '.signature.txt';

	parameter<bool>    StoreExists       := ExistingFile('', expand(., Path + '/0Dictionary.dms')) != '';
	parameter<bool>    SignatureExists   := ExistingFile('', expand(., SignatureFile)) != '';
	parameter<string>  StoredSignature   : StorageName = "=SignatureFile", StorageType = "str", StorageReadOnly = "true";
	parameter<bool>    SignatureMatches  := = SignatureExists ? 'StoredSignature == Signature' : 'false';
	parameter<string>  Gate              := !SignatureExists || SignatureMatches ? 'ok' : 'other signature'
	,	IntegrityCheck = "!SignatureExists || SignatureMatches";
	parameter<uint32>  PathLength        := strlen(expand(., Path)) + strlen('/0Dictionary.dms');
	parameter<string>  PathGate          := PathLength <= ModelParameters/MaxPathLength ? 'ok' : 'too long'
	,	IntegrityCheck = "PathLength <= ModelParameters/MaxPathLength";
	parameter<string>  StoragePath       := Gate == 'ok' && PathGate == 'ok' ? Path : '';
	parameter<bool>    IsValid           := StoragePath != '' && SignatureMatches && StoreExists;

	container          Write             : StorageName = "=StoragePath"
	{
		attribute<float32> dist (Places) := Calc;
	}
	parameter<string>  WriteSignature    := Signature, StorageName = "=SignatureFile", StorageType = "str", ExplicitSuppliers = "Write/dist";
	attribute<float32> Make     (Places) := Write/dist, ExplicitSuppliers = "WriteSignature";

	container          Read              : StorageName = "=StoragePath", StorageReadOnly = "true";
	attribute<float32> Distance (Places) := = IsValid ? 'Read/dist' : 'Make';
}
```

With `Places` of 1000 elements and `MaxDist` at 1500, the first run writes `Distances_215bfc1b.mmd` and then its signature file, and a second run reads the store without calculating. With `MaxDist` at 2000 the name becomes `Distances_06056708.mmd`, and the model calculates and writes that store and leaves the first one as it is.

A model with many decoupled files puts steps 2 to 6 in one [[Template]] and instantiates it per file with the path, the signature and the names of the writers, as the models below do.

## consequences

- Files made with other settings stay on disk. That makes switching between variants cheap, but the folder grows. Remove old files by hand, each store together with its signature file; the signature files show what each store is.
- A change to an expression that alters the content needs a higher revision number in the signature. Without it, the model reads a file made by the old expression.
- While you develop the calculation behind a decoupled file, a switch in ModelParameters that forces recalculation, whatever the signature says, saves raising the revision after every edit: add it to the condition of `IsValid`.
- Files in a shared source data folder are delivered rather than calculated. They carry their vintage or delivery date in their name and need no signature.

## in use

- The [RSopen](https://github.com/ObjectVision/RSopen) land-use model uses the pattern for its decoupled files, mostly tif, through the template [DecoupledFile_T](https://github.com/ObjectVision/RSopen/blob/main/cfg/main/Templates/DecoupledFile_T.dms). It calls the signature a fingerprint and the signature file `<name>.params.txt`, has an item `Explanation` that shows why a file is or is not reused, and has a model parameter, `AlwaysRemakeDecoupledFiles`, that switches reuse off altogether.
- NetworkModel_PBL, a travel-time model of PBL, uses the same hash for its OSM network cache, its car cache, its caches of the walking and cycling legs to and from the stops, its cache of public transport chains, and its output folders. The signature of an output folder contains the signatures of the caches it is calculated from. It writes the signature before the content, so a signature file there does not prove that the content is complete; a separate file written after the content does that.
