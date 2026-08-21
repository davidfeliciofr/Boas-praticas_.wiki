Velocímetro de Horas (HTML) =
VAR vEQ2 =
    COALESCE (
        [EQ2 - Consumo de Horas Ajustado pelo Prazo],
        0
    ) * 100

VAR MaxEscala = 150
VAR ValorClamp =
    MIN (
        MAX ( vEQ2, 0 ),
        MaxEscala
    )

VAR Cx = 140
VAR Cy = 135
VAR Rarc = 88
VAR DeltaAng = RADIANS ( 3 )

VAR CorFaixa =
    SWITCH (
        TRUE (),
        vEQ2 <= 100, "#1E9E5A",
        vEQ2 <= 110, "#F28C28",
        "#D93636"
    )

VAR AnguloAtualDeg =
    180
        * (
            1
                - DIVIDE (
                    ValorClamp,
                    MaxEscala
                )
        )

VAR AnguloAtualRad =
    RADIANS ( AnguloAtualDeg )

VAR AnguloMetaRad =
    RADIANS (
        180
            * (
                1
                    - DIVIDE (
                        100,
                        MaxEscala
                    )
            )
    )

VAR PontoEsquerdo =
    FORMAT (
        Cx - Rarc,
        "0.00",
        "en-US"
    )
        & ","
        & FORMAT (
            Cy,
            "0.00",
            "en-US"
        )

VAR PontoDireito =
    FORMAT (
        Cx + Rarc,
        "0.00",
        "en-US"
    )
        & ","
        & FORMAT (
            Cy,
            "0.00",
            "en-US"
        )

VAR ArcEndX =
    FORMAT (
        Cx + Rarc * COS ( AnguloAtualRad ),
        "0.00",
        "en-US"
    )

VAR ArcEndY =
    FORMAT (
        Cy - Rarc * SIN ( AnguloAtualRad ),
        "0.00",
        "en-US"
    )

VAR ArcFundo =
    "<path
        d=""M" & PontoEsquerdo
            & " A" & Rarc & "," & Rarc
            & " 0 0,1 " & PontoDireito & """
        stroke=""#E8EAED""
        stroke-width=""16""
        stroke-linecap=""round""
        fill=""none""
    />"

VAR ArcProgresso =
    IF (
        ValorClamp > 0,
        "<path
            d=""M" & PontoEsquerdo
                & " A" & Rarc & "," & Rarc
                & " 0 0,1 "
                & ArcEndX & "," & ArcEndY & """
            stroke=""" & CorFaixa & """
            stroke-width=""16""
            stroke-linecap=""round""
            fill=""none""
        />",
        ""
    )

VAR TicksMenores =
    CONCATENATEX (
        GENERATESERIES ( 0, 150, 5 ),
        VAR Ang =
            RADIANS (
                180
                    * (
                        1
                            - DIVIDE (
                                [Value],
                                150
                            )
                    )
            )
        VAR X1 =
            Cx + 93 * COS ( Ang )
        VAR Y1 =
            Cy - 93 * SIN ( Ang )
        VAR X2 =
            Cx + 99 * COS ( Ang )
        VAR Y2 =
            Cy - 99 * SIN ( Ang )
        RETURN
            "<line
                x1=""" & FORMAT ( X1, "0.00", "en-US" ) & """
                y1=""" & FORMAT ( Y1, "0.00", "en-US" ) & """
                x2=""" & FORMAT ( X2, "0.00", "en-US" ) & """
                y2=""" & FORMAT ( Y2, "0.00", "en-US" ) & """
                stroke=""#D0D3D7""
                stroke-width=""1.2""
            />",
        ""
    )

VAR TicksMaiores =
    CONCATENATEX (
        GENERATESERIES ( 0, 150, 25 ),
        VAR Ang =
            RADIANS (
                180
                    * (
                        1
                            - DIVIDE (
                                [Value],
                                150
                            )
                    )
            )
        VAR X1 =
            Cx + 92 * COS ( Ang )
        VAR Y1 =
            Cy - 92 * SIN ( Ang )
        VAR X2 =
            Cx + 104 * COS ( Ang )
        VAR Y2 =
            Cy - 104 * SIN ( Ang )
        VAR XT =
            Cx + 117 * COS ( Ang )
        VAR YT =
            Cy - 117 * SIN ( Ang )
        RETURN
            "<line
                x1=""" & FORMAT ( X1, "0.00", "en-US" ) & """
                y1=""" & FORMAT ( Y1, "0.00", "en-US" ) & """
                x2=""" & FORMAT ( X2, "0.00", "en-US" ) & """
                y2=""" & FORMAT ( Y2, "0.00", "en-US" ) & """
                stroke=""#7A7F87""
                stroke-width=""1.8""
            />

            <text
                x=""" & FORMAT ( XT, "0.00", "en-US" ) & """
                y=""" & FORMAT ( YT, "0.00", "en-US" ) & """
                font-size=""9.5""
                font-weight=""500""
                fill=""#7A7F87""
                text-anchor=""middle""
                dominant-baseline=""middle""
            >"
                & FORMAT ( [Value], "0" )
                & "
            </text>",
        ""
    )

VAR MarcadorAtual =
    "<polygon
        points="""
            & FORMAT (
                Cx + 109 * COS ( AnguloAtualRad ),
                "0.00",
                "en-US"
            )
            & ","
            & FORMAT (
                Cy - 109 * SIN ( AnguloAtualRad ),
                "0.00",
                "en-US"
            )
            & " "
            & FORMAT (
                Cx + 98 * COS ( AnguloAtualRad - DeltaAng ),
                "0.00",
                "en-US"
            )
            & ","
            & FORMAT (
                Cy - 98 * SIN ( AnguloAtualRad - DeltaAng ),
                "0.00",
                "en-US"
            )
            & " "
            & FORMAT (
                Cx + 98 * COS ( AnguloAtualRad + DeltaAng ),
                "0.00",
                "en-US"
            )
            & ","
            & FORMAT (
                Cy - 98 * SIN ( AnguloAtualRad + DeltaAng ),
                "0.00",
                "en-US"
            )
        & """
        fill=""" & CorFaixa & """
    />"

VAR MarcadorMeta =
    "<polygon
        points="""
            & FORMAT (
                Cx + 109 * COS ( AnguloMetaRad ),
                "0.00",
                "en-US"
            )
            & ","
            & FORMAT (
                Cy - 109 * SIN ( AnguloMetaRad ),
                "0.00",
                "en-US"
            )
            & " "
            & FORMAT (
                Cx + 98 * COS ( AnguloMetaRad - DeltaAng ),
                "0.00",
                "en-US"
            )
            & ","
            & FORMAT (
                Cy - 98 * SIN ( AnguloMetaRad - DeltaAng ),
                "0.00",
                "en-US"
            )
            & " "
            & FORMAT (
                Cx + 98 * COS ( AnguloMetaRad + DeltaAng ),
                "0.00",
                "en-US"
            )
            & ","
            & FORMAT (
                Cy - 98 * SIN ( AnguloMetaRad + DeltaAng ),
                "0.00",
                "en-US"
            )
        & """
        fill=""#60656C""
    />"

VAR ResultadoCentral =
    "<g class=""resultadoCentral"">
        <text
            x=""140""
            y=""112""
            font-family=""Segoe UI, Arial, sans-serif""
            font-size=""31""
            font-weight=""700""
            fill=""" & CorFaixa & """
            text-anchor=""middle""
            dominant-baseline=""middle""
        >"
            & FORMAT ( vEQ2, "0.0" )
            & "%
        </text>

        <text
            x=""140""
            y=""135""
            font-family=""Segoe UI, Arial, sans-serif""
            font-size=""9""
            font-weight=""600""
            letter-spacing=""1.1""
            fill=""#8A8F97""
            text-anchor=""middle""
        >
            CONSUMO
        </text>
    </g>"

VAR _Html =
    "<style>
        @keyframes resultadoEntrada {
            0% {
                opacity: 0;
                filter: drop-shadow(0 0 0 transparent);
            }

            65% {
                opacity: 1;
                filter: drop-shadow(0 0 7px " & CorFaixa & "55);
            }

            100% {
                opacity: 1;
                filter: drop-shadow(0 0 2px " & CorFaixa & "33);
            }
        }

        .velocimetro {
            width: 380px;
            height: 225px;
            min-width: 380px;
            max-width: 380px;
            min-height: 225px;
            max-height: 225px;
            margin: 0 auto;
            padding: 0;
            overflow: hidden;
            box-sizing: border-box;
            font-family: 'Segoe UI', Arial, sans-serif;
            text-align: center;
        }

        .titulo {
            width: 100%;
            height: 26px;
            margin: 0;
            padding: 0;
            color: #747A82;
            font-size: 16px;
            font-weight: 600;
            line-height: 26px;
            white-space: nowrap;
        }

        .resultadoCentral {
            animation: resultadoEntrada .65s ease-out both;
        }

        .velocimetro svg {
            display: block;
            width: 350px;
            height: 195px;
            min-width: 350px;
            max-width: 350px;
            min-height: 195px;
            max-height: 195px;
            margin: 0 auto;
            padding: 0;
            overflow: visible;
        }

        @media (prefers-reduced-motion: reduce) {
            .resultadoCentral {
                animation: none;
            }
        }
    </style>

    <div class=""velocimetro"">
        <div class=""titulo"">
            Ritmo do Projeto (Horas)
        </div>

        <svg
            viewBox=""0 0 280 160""
            width=""350""
            height=""195""
            preserveAspectRatio=""xMidYMid meet""
        >"
            & ArcFundo
            & ArcProgresso
            & TicksMenores
            & TicksMaiores
            & MarcadorMeta
            & MarcadorAtual
            & ResultadoCentral
        & "</svg>
    </div>"

RETURN
    _Html![alt](url)