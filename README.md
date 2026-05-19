PlayerMovement : MonoBehaviour
{
    public CharacterController controller;
    public float speed = 12f;
    public float gravity = -9.81f;
    Vector3 velocity;

    void Update()
    {
        // कीबोर्ड से इनपुट लेना (W, A, S, D)
        float x = Input.GetAxis("Horizontal");
        float z = Input.GetAxis("Vertical");

        // मूवमेंट की दिशा तय करना
        Vector3 move = transform.right * x + transform.forward * z;

        // प्लेयर को मूव करना
        controller.Move(move * speed * Time.deltaTime);

        // ग्रेविटी (गुरुत्वाकर्षण) लागू करना ताकि प्लेयर हवा में न उड़े
