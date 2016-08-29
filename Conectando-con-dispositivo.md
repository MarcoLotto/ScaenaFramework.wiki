### Metodos de callback

Estos métodos son definidos en WindowConnector y pueden ser implementados en la clase de entrada de la aplicación, myWindow (esta debe extender de la primera). Cada método será invocado ante una situación diferente.

Invocado cuando se cierra la aplicación: `void OnClose(void)`
      
Called when Mouse button is pressed: `void OnMouseDown(int button, int x, int y)`
      
    //! Called when Mouse button is released
    void OnMouseUp(int button, int x, int y)
      
    //! Called when Mouse is moved (without pressing any button)
    void OnMouseMove(int x, int y)
      
    //! Called while Left Mouse button is pressed.
    void OnLeftMouseDrag(int x, int y)
      
    //! Called when mouse wheel is used
    void OnMouseWheel(int nWheelNumber, int nDirection, int x, int y)
      
    //! Called when a key is pressed on keyboard
    void OnKeyDown(int nKey, char cAscii)
      
    //! Called when a key is released on keyboard
    void OnKeyUp(int nKey, char cAscii) 
	
	//! Es llamado cuando se realiza un evento con una pantalla o panel tactil
	void OnTouchEvent(TouchEvent* event)

	//! Actualiza la informacion de los sensore
	void OnSensorsUpdate(SensorsData data)
      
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