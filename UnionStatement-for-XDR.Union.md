```elixir
```
```elixir
defmodule XDR.UnionStatementType do
  @behaviour XDR.Declaration
  alias XDR.StatementType

  defstruct discriminant: XDR.Enum, arms: nil, struct: nil

  @arms [
    ST_PREPARE: XDR.Int.new(60),
    ST_CONFIRM: XDR.String.new("Confirm"),
    ST_EXTERNALIZE: XDR.Bool.new(false),
    ST_NOMINATE: XDR.Float.new(3.46)
  ]

  @spec new(any) :: XDR.UnionStatementType.t()
  def new(identifier),
    do: %XDR.UnionStatementType{
      discriminant: StatementType.new(identifier),
      arms: @arms,
      struct: %{discriminant: XDR.Enum}
    }

  @impl XDR.Declaration
  def encode_xdr(%XDR.UnionStatementType{} = union), do: XDR.Union.encode_xdr(union)

  @impl XDR.Declaration
  def encode_xdr!(%XDR.UnionStatementType{} = union), do: encode_xdr(union) |> elem(1)

  @impl XDR.Declaration
  def decode_xdr(bytes, union \\ new(nil))
  def decode_xdr(bytes, %XDR.UnionStatementType{} = union) do
    XDR.Union.decode_xdr(bytes, union)
  end

  @impl XDR.Declaration
  def decode_xdr!(bytes, union \\ new(nil))
  def decode_xdr!(bytes, %XDR.UnionStatementType{} = union) do
    XDR.Union.decode_xdr!(bytes, union)
  end
end
```