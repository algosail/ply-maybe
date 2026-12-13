# @plylang/maybe

## @plylang/maybe/Maybe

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

#### `.isNothing ( ( Maybe a ) -- Bool ) ::`

True when the value is Nothing.

#### `.maybe ( ( Maybe a ) ( a -- b ) b -- b ) ::`

Applies the quotation to Just, or returns the default on Nothing.

#### `.maybe_ ( ( Maybe a ) ( a -- b ) ( -- b ) -- b ) ::`

Applies the first quotation to Just, or calls the fallback quotation on Nothing.

#### `.fromMaybe ( ( Maybe a ) a -- a ) ::`

Extracts Just, or returns the default on Nothing.

#### `.fromMaybe_ ( ( Maybe a ) ( -- a ) -- a ) ::`

Extracts Just, or calls the fallback quotation on Nothing.

#### `.fromJust ( ( Maybe a ) -- a ) ::`

Extracts Just, throwing an error on Nothing.

#### `.whenMaybe ( Bool a -- ( Maybe a ) ) ::`

Wraps the value in Just when the condition holds, or returns Nothing otherwise.

#### `.optional ( Alternative f => ( f a ) -- ( f ( Maybe a ) ) ) ::`

Runs an Alternative computation, falling back to Nothing if it fails.

#### `.justs ( Filterable f, Functor f => ( f ( Maybe a ) ) -- ( f a ) ) ::`

Keeps every Just value in the structure.

