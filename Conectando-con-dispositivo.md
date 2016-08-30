### Metodos de callback

Estos métodos son definidos en WindowConnector y pueden ser implementados en la clase de entrada de la aplicación, myWindow (esta debe extender de la primera). Cada método será invocado ante una situación diferente.

Invocado cuando se cierra la aplicación: `void OnClose(void)`
      
Invocado cuando el botón del mouse es presionado: `void OnMouseDown(int button, int x, int y)`
      
Invocado cuando el botón del mouse es liberado: `void OnMouseUp(int button, int x, int y)`
      
Invocado cuando se mueve el mouse: `void OnMouseMove(int x, int y)`
      
Invocado cuando se presiona el boton izquierdo del mouse: `void OnLeftMouseDrag(int x, int y)`
      
Invocado cuando se utiliza la rueda del mouse: `void OnMouseWheel(int nWheelNumber, int nDirection, int x, int y)`
      
Invocado cuando se presiona una tecla del teclado: `void OnKeyDown(int nKey, char cAscii)`
      
Invocado cuando se suelta una tecla del teclado: `void OnKeyUp(int nKey, char cAscii)`
	
Invocado cuando se realiza un evento con una pantalla o panel táctil:	`void OnTouchEvent(TouchEvent* event)`

Invocado regularmente para actualizar la información de los sensores: `void OnSensorsUpdate(SensorsData data)`
      
    // ***Comandos****************
      
    //! Force Repaint
    void Repaint();
      
    //! Sets window to fullscreen or windowed mode.
    void  SetFullscreen(bool bFullscreen);
      
    //! Hide the window
    void Hide();
      
    //! Show the window
    void Show();
     
    //! Close the window
    void  Close(); 
	
	//! Pide el tiempo actual en milisegundos al sistema operativo
	static int GetOSCurrentTime();

	//! Solicita la escritura de una cadena por stdout del sistema operativo
	static void writeToStdout(const char* message);
	
	//! Cambia entre el back y el front buffer, y finaliza con todas las operaciones pendientes en GPU
	static void SwapBuffers();

	//! Devuelve la ruta del directorio base de la aplicacion
    static string getBaseApplicationPath();

	//! Setea la ruta del directorio base de la aplicacion
	static void setBaseApplicationPath(string basePath);
    
    //! Devuelve la ruta del directorio de archivos de configuracion de la aplicacion
    static string getApplicationConfigurationPath();
    
    //! Setea la ruta del directorio de archivos de configuracion de la aplicacion
    static void setApplicationConfigurationPath(string basePath);

	//! Abre/cierra el teclado (usualmente por soft) del dispositivo 
	static void openKeyboard();
	static void closeKeyboard();

	//! Hace vibrar (si esta disponible) al dispositivo
	static void vibrate(int timeInMilliseconds);