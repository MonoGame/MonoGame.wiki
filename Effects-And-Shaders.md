See http://www.monogame.net/documentation/

A simple pass-through shader for Monogame:

	sampler TextureSampler : register(s0);


	float4 main(float4 position : SV_Position, float4 color : COLOR0, float2 texCoord : TEXCOORD0) : COLOR0
	{
		float4 tex = tex2D(TextureSampler, texCoord);
		return tex*color;
	}


	technique Technique1
	{
		pass Pass1
		{
			PixelShader = compile ps_5_0 main();
		}
	}

Can be used like this:

        var effect = effects["test"];
        spriteBatch.Begin(SpriteSortMode.Immediate, BlendState.AlphaBlend);
        {
            effect.CurrentTechnique.Passes[0].Apply();
            // draw here
        }
        spriteBatch.End();