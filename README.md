# @plylang/maybe

Optional values (Just a | Nothing) with full prelude typeclass instances and safe unwrapping helpers.

### Types

#### `.Maybe ( a. Just a | Nothing ) ;`

A missing value or a present one.

### Instances

- `Show a => Show ( Maybe a )`
- `Setoid a => Setoid ( Maybe a )`
- `Ord a => Ord ( Maybe a )`
- `Semigroup a => Semigroup ( Maybe a )`
- `Semigroup a => Monoid ( Maybe a )`
- `Filterable Maybe`
- `Functor Maybe`
- `Apply Maybe`
- `Chain Maybe`
- `Applicative Maybe`
- `Monad Maybe`
- `Alt Maybe`
- `Plus Maybe`
- `Alternative Maybe`
- `Foldable Maybe`
- `Traversable Maybe`

### Words

#### `.isJust ( ( Maybe a ) -- Bool ) ::`

True when the value is Just.

```ply
5 Just isJust   ' => true
Nothing isJust  ' => false
```

#### `.isNothing ( ( Maybe a ) -- Bool ) ::`

True when the value is Nothing.

```ply
5 Just isNothing   ' => false
Nothing isNothing  ' => true
```

#### `.maybe ( ( Maybe a ) ( a -- b ) b -- b ) ::`

Applies the quotation to Just, or returns the default on Nothing.

```ply
4 Just [ inc ] 0 maybe   ' => 5
Nothing [ inc ] 0 maybe  ' => 0
```

#### `.maybe_ ( ( Maybe a ) ( a -- b ) ( -- b ) -- b ) ::`

Applies the first quotation to Just, or calls the fallback quotation on Nothing.

```ply
4 Just [ inc ] [ 0 ] maybe_   ' => 5
Nothing [ inc ] [ 0 ] maybe_  ' => 0
```

#### `.fromMaybe ( ( Maybe a ) a -- a ) ::`

Extracts Just, or returns the default on Nothing.

```ply
42 Just 0 fromMaybe  ' => 42
Nothing 0 fromMaybe  ' => 0
```

#### `.fromMaybe_ ( ( Maybe a ) ( -- a ) -- a ) ::`

Extracts Just, or calls the fallback quotation on Nothing.

```ply
5 Just [ 0 ] fromMaybe_   ' => 5
Nothing [ 0 ] fromMaybe_  ' => 0
```

#### `.fromJust ( ( Maybe a ) -- a ) ::`

Extracts Just, throwing an error on Nothing.

#### `.whenMaybe ( Bool a -- ( Maybe a ) ) ::`

Wraps the value in Just when the condition holds, or returns Nothing otherwise.

```ply
true 5 whenMaybe   ' => 5 Just
false 5 whenMaybe  ' => Nothing
```

#### `.optional ( Alternative f => ( f a ) -- ( f ( Maybe a ) ) ) ::`

Runs an Alternative computation, falling back to Nothing if it fails.

```ply
5 Just optional   ' => 5 Just Just
Nothing optional  ' => Nothing Just
```

#### `.justs ( Filterable f, Functor f => ( f ( Maybe a ) ) -- ( f a ) ) ::`

Keeps every Just value in the structure.

```ply
< "foo" Just Nothing "baz" Just > justs  ' => < "foo" "baz" >
```

