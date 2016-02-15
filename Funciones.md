#Contar camas de cada habitación:

Cuando añadimos una cama a una habitación, sumamos 1, al numero de camas de dicha habitación.



      camas = fields.Integer('Camas', size=5)
      camas_id = fields.Many2many('product.template', string = 'Camas')

      def _compute_camas(self):
       self.camas=0
       for cam in self.camas_id:
        self.camas=self.camas + 1


La relacion de camas_id, debería de ser one2many, pero al hacer esto, nos da un error de singleton si creamos mas de una cama en cada habitación.


#Calcular el aforo de una ubicación:
Sumando el numero de camas de cada habitación que está en esa ubicación.


     habitacion_id = fields.Many2many('habitacion', string='Habitaciones')
     def _compute_aforo(self):
       self.aforo=0
       for af in self.habitacion_id:
         self.aforo= self.aforo + af.camas


