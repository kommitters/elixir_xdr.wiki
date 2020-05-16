```elixir
defmodule UnionStatementType do
  @behaviour XDR.Declaration

  defstruct declarations: nil, identifier: nil

  @scp_statement_type [
    SCP_ST_PREPARE: 0,
    SCP_ST_CONFIRM: 1,
    SCP_ST_EXTERNALIZE: 2,
    SCP_ST_NOMINATE: 3
  ]

  def new(identifier),
    do: %UnionStatementType{declarations: @scp_statement_type, identifier: identifier}

  @impl XDR.Declaration
  defdelegate encode_xdr(enum), to: XDR.Enum

  @impl XDR.Declaration
  defdelegate encode_xdr!(enum), to: XDR.Enum

  @impl XDR.Declaration
  def decode_xdr(bytes, struct \\  %{declarations: @scp_statement_type})
  def decode_xdr(bytes, struct) do
    {%{identifier: identifier}, rest} = XDR.Enum.decode_xdr!(bytes, struct)
    {:ok, {new(identifier), rest}}
  end

  @impl XDR.Declaration
  def decode_xdr!(bytes, struct \\  %{declarations: @scp_statement_type})
  def decode_xdr!(bytes, struct), do: decode_xdr(bytes, struct) |> elem(1)
end
```