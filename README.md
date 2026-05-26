# Etapa-5---Fase-Final-Entrega-del-Videojuego-Funcional
using System.Numerics;
using Unity.VisualScripting;
using UnityEngine;

public class movmenhero : MonoBehaviour
{
    public float velocidad = 5f;
    public float fuerzaSalto = 10f;
    public float fuerzaRebote = 10;
    public float longituRaycast = 0.1f;
    public LayerMask capaSuelo;

    private bool enSuelo;
    private bool recibiendoDanio;
    private bool atacando;
    private Rigidbody2D rb;

    public Animator animator;
    // Start is called once before the first execution of Update after the MonoBehaviour is created
    void Start()
    {
        rb = GetComponent<Rigidbody2D>();    
    }

    // Update is called once per frame
    void Update()
    {
        if (!atacando)
        {
             Movimiento();

        RaycastHit2D RaycastHit2D = Physics2D.Raycast(transform.position, UnityEngine.Vector2.down, longituRaycast, capaSuelo);
        enSuelo =RaycastHit2D.collider != null;

        if (enSuelo && Input.GetKeyDown(KeyCode.Space))
        {
            rb.AddForce(new UnityEngine.Vector2(0f, fuerzaSalto), ForceMode2D.Impulse);
        }
        }
        Movimiento();

        RaycastHit2D hit = Physics2D.Raycast(transform.position, UnityEngine.Vector2.down, longituRaycast, capaSuelo);
        enSuelo =hit.collider != null;

        if (enSuelo && Input.GetKeyDown(KeyCode.Space) && !recibiendoDanio)
        {
            rb.AddForce(new UnityEngine.Vector2(0f, fuerzaSalto), ForceMode2D.Impulse);
        }

        if (Input.GetKeyDown(KeyCode.M) && !atacando && enSuelo)
        {
            Atacando();
        }

        animator.SetBool("ensuelo", enSuelo);
        animator.SetBool("Atacando", atacando);
        animator.SetBool("Danio", recibiendoDanio);
    }

    public void Movimiento()
    {
         float velocidadX =Input.GetAxis("Horizontal")*Time.deltaTime*velocidad;

        animator.SetFloat("movment", velocidadX*velocidad);

        if (velocidadX < 0)
        {
            transform.localScale = new UnityEngine.Vector3(-1,1,1);
        }
        if (velocidadX > 0)
        {
            transform.localScale = new UnityEngine.Vector3(1,1,1);
        }
    
        UnityEngine.Vector3 posicion = transform.position;
        if (!recibiendoDanio)
        transform.position = new UnityEngine.Vector3(velocidadX + posicion.x, posicion.y, posicion.z);
    }
    
    public void Atacando()
    {
        atacando = true;
    }

    public void DesactivaAtaque()
    {
        atacando = false;
    } 

    public void RecibeDanio(UnityEngine.Vector2 direccion, int cantDanio)
    {
        if(!recibiendoDanio)
        {
            recibiendoDanio = true;
            UnityEngine.Vector2 rebote = new UnityEngine.Vector2(transform.position.x - direccion.x, 1).normalized;
            rb.AddForce(rebote* fuerzaRebote, ForceMode2D.Impulse);
        }
    }

    public void DesactivaDanio()
    {
        recibiendoDanio = false;
    }

    void OrawGizmos()
    {
        Gizmos.color = Color.red;
        Gizmos.DrawLine(transform.position, transform.position + UnityEngine.Vector3.down * longituRaycast);
    }
}
