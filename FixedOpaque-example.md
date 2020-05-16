```elixir
defmodule XDR.ComplementBinarySize do
  @behaviour XDR.Declaration

  # We can define the static length for this implementation
  @length 5

  defstruct opaque: nil, length: nil

  @type t :: %XDR.ComplementBinarySize{opaque: binary, length: integer}

  # The received value must be binary
  def new(bytes) do
    %XDR.ComplementBinarySize{opaque: bytes, length: @length}
  end

  @impl XDR.Declaration
  @spec encode_xdr(t()) :: {:ok, binary}
  defdelegate encode_xdr(static_length), to: XDR.FixedOpaque

  @impl XDR.Declaration
  @spec encode_xdr!(t()) :: binary
  defdelegate encode_xdr!(static_length), to: XDR.FixedOpaque

  @impl XDR.Declaration
  @spec decode_xdr(bytes :: binary, %{length: integer()}) :: {:ok, {t(), binary}}
  def decode_xdr(bytes, struct \\ %{length: @length})

  def decode_xdr(bytes, struct) do
    {fixed_opaque, rest} = XDR.FixedOpaque.decode_xdr!(bytes, struct)

    decoded_static_length = fixed_opaque.opaque |> new()

    {:ok, {decoded_static_length, rest}}
  end

  @impl XDR.Declaration
  @spec decode_xdr!(bytes :: binary, %{length: integer()}) :: {t(), binary}
  def decode_xdr!(bytes, struct \\ %{length: @length})
  def decode_xdr!(bytes, struct), do: decode_xdr(bytes, struct) |> elem(1)
end
```
